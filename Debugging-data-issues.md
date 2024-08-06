# Debugging data issues

### DON'T PANIC!

Many issues can arise in the Metro galaxy, from the shallowest part of the frontend to the deepest depths of the backend. However, these issues generally fall into [three broad categories](#categories-of-failure):

- [Data is missing](#data-is-missing)
- [Data is incorrect](#data-is-incorrect)
- [Something is amiss with metadata](#something-is-amiss-with-metadata) (packets, cached documents, search index)
- Appendices
    - [More on Airflow](#more-on-airflow)
    - [View an entity in the Councilmatic database](#view-an-entity-in-the-councilmatic-database)
    - [Inspect the scraper logs](#inspect-the-scraper-logs)

## Categories of failure

This section expounds on common culprits in our three categories of failure: missing data, incorrect data, and issues with metadata. The culprits are ordered from most to least likely, therefore we suggest moving through the category relevant to your problem in order until you identify the issue.

### Data is missing

#### Scrape failures

Our scrapers are brittle by design, i.e., they will generally fail if they try to ingest data that is formatted incorrectly. If there has been a scrape failure, there should be a corresponding exception in [the `scrapers-lametro` project in Sentry](https://datamade.sentry.io/projects/scrapers-lametro/?project=4504447849201664).

Common exceptions include `OperationalError`, which indicates that something went awry with the database (e.g., not enough disk space) and `ScraperError`, which indicates a particular issue with the one of the scrapers.

If you don't see an issue in Sentry, but you have reason to believe there was an error (or that our integration with Sentry is faulty), you can [follow our documentation for finding errors in the scraper logs](#inspect-the-scraper-logs).

If there is not an error in Sentry or in the scraper logs, then the scrape ran. 

#### Scraping collisions

Most support issues in recent memory have had to do with data failing to appear because [our regularly scheduled full scrape has prevented the fast full scrapes from running at the top of every hour](https://github.com/datamade/scrapers-us-municipal/issues/38). We have stopped running the full scrape on Fridays (that is, [early Saturday morning in UTC time](https://github.com/datamade/scrapers-us-municipal/pull/50)) to mitigate this class of issue. 

Moreover, the transition to Airflow has eliminated the problem of collisions, since we run scraping tasks in containers. 

#### Inaccurate timestamps in the Legistar API

If scrapes are running, by far the most common source of issues is the scraper failing to capture changes to a bill or event. The root issue is that we rely on timestamps that should indicate an update to determine which bills and events to scrape. In reality, these timestamps do not always update when a change is made to an event or bill in Legistar. We have a couple of strategies to get around this:

1. During [the Friday support window](https://github.com/datamade/la-metro-dashboard/blob/ac416e5e03f6a97fb9b0c6112093c679cefb0d1c/dags/constants.py#L41-L59), we scrape all events and bills at the top of every hour.
2. When we run windowed scrapes, we scrape all events and bills with timestamps within _or after_ the given window. This is because upcoming events and bills are the ones that are most likely to change. For example, a scrape with a one-hour window will scrape any events that have changed in the past hour, plus any events with a future start date. Here is [a complete list of the timestamps we consider](https://docs.google.com/document/d/1LjZ61g4s-eiP-aWo4GVoOv27SF7iZ8npLV6Gg9b_BsI/edit?usp=sharing) when scraping events and bills.

Taken together, these strategies _should_ ensure that any change appears on the Metro site within an hour of being made, however edge cases can happen!

To determine whether timestamps are causing the problem, follow [our documentation for viewing an entity](#view-an-entity-in-the-councilmatic-database) to ascertain when an entity was last updated in the Councilmatic database and compare it to [the timestamps we consider](https://docs.google.com/document/d/1LjZ61g4s-eiP-aWo4GVoOv27SF7iZ8npLV6Gg9b_BsI/edit?usp=sharing) in windowed scrapes. If the entity has not been updated in Councilmatic since the latest timestamp in the Legistar API, [follow our documentation on commands to know](https://github.com/datamade/la-metro-councilmatic/wiki/Commands-to-know) to run a broader scrape (for events) or a targeted scrape (for bills).

#### Deeper problems

If the scrapes and ETL pipeline are running as expected, but data is missing, then there is a deeper issue. A good first question: What are the most recent changes in the scraper codebase? Could this have caused unusual behavior?

The scrapers work through the cooperation of several repos, and the bug fix may require investigating one or more of these repos.

- [`Metro-Records/scrapers-lametro`](https://github.com/Metro-Records/scrapers-lametro) contains Metro-specific code for the `Bill`, `Event`, and `Person` scrapers. If you need to patch the scraper code, create a PR against this repo.
- [`Metro-Records/la-metro-dashboard`](https://github.com/Metro-Records/la-metro-dashboard) is the Airflow app that schedules scrapes and the scripts that define them. If you need to change the scheduling of scrapes, create a PR against this repo.
- [`opencivicdata/python-legistar-scraper/tree/master/legistar`](https://github.com/opencivicdata/python-legistar-scraper/tree/master/legistar) contains the `LegistarScraper` and `LegistarAPIScraper` variants, from which the Metro scrapers inherit. If you need to patch the Legistar scraping code, create a PR against this repo.
- All scrapers depend on [the `pupa` framework](https://github.com/opencivicdata/pupa) for scraping and importing data using the OCD standard. In the unlikely event that you need to patch `pupa`, create a fork, then submit a PR against this repo.

N.b., the Airflow instance is configured to use images built from the latest version of the scraper code. [Read more on that here](https://github.com/datamade/la-metro-dashboard#application-dependencies).

If you make relevant changes to a dependency of the scrapers (e.g., `pupa` or `python-legistar`), you need to [tag a new release of the scrapers](https://github.com/datamade/scrapers-us-municipal/#deploying-changes) so the change is captured in the scraper image in DockerHub.

### Data is incorrect

#### Legistar contains the wrong data

Data issues can occur when the Legistar API or web interface displays the wrong information. This generally happens with Metro staff enters information that is incorrect.

If Metro reports that data is incorrect, follow [our documentation for viewing an entity](#view-an-entity-in-the-councilmatic-database) to inspect the problematic object and view its sources in the Legistar API. If the erroneous data matches the API sources, report the error the Metro and wait for them to resolve the issue.

#### Metro has deleted data from Legistar

`pupa`, our scraping framework, [doesn't know how to identify information that has been deleted](https://github.com/opencivicdata/pupa/issues/295). Sometimes, we scrape information that Metro later removes. 

If this happens for a bill or event, follow [this gist](https://gist.github.com/reginafcompton/2cb4d690c0253a22305929a334753959) to remove the deleted data from the OCD API, Councilmatic database, and (for bills) the Solr index.

If this happens for a membership, shell into the server and remove the membership through the ORM. It's easiest to get at this through the relevant person, e.g.,

```python
from lametro.models import *
LAMetroPerson.objects.get(family_name='Mitchell')
<LAMetroPerson: Holly Mitchell>
LAMetroPerson.objects.get(family_name='Mitchell').memberships.filter(organization__name__endswith='Committee')
<QuerySet [<Membership: Holly Mitchell in Operations, Safety, and Customer Experience Committee (Member)>, <Membership: Holly Mitchell in Finance, Budget and Audit Committee (Member)>]>
LAMetroPerson.objects.get(family_name='Mitchell').memberships.filter(organization__name__endswith='Committee').count()
2
LAMetroPerson.objects.get(family_name='Mitchell').memberships.filter(organization__name__endswith='Committee').delete()
(2, {'lametro.Membership': 2})
```

#### Deeper issues

Sometimes, there is not a problem with the data, but rather there is an error in how it is displayed in the Metro Councilmatic instance. This class of issues is generally very rare. As with deeper issues with the scrapers, a helpful first question is: What are the most recent changes, and could they be the source of the problem you're seeing?

Base models and view logic are defined in [django-councilmatic](https://github.com/datamade/django-councilmatic/tree/2.5). Metro generally uses the most recent release of the 2.5.x series, so be sure you're consulting the `2.5` branch of `django-councilmatic` when you start spelunking.

Metro makes a number of customizations to the models and view logic in this repository. Consult [the most recent release](https://github.com/datamade/la-metro-councilmatic/releases) to view the code that's deployed to production.

N.b., the Airflow instance is configured to use images built from the latest version of the Metro application code. [Read more on that here](https://github.com/datamade/la-metro-dashboard#application-dependencies).

If you make relevant changes to a dependency of the application (e.g., `django-councilmatic`), you need to update the dependency in the application and [tag a new release of the app](https://github.com/datamade/la-metro-councilmatic/releases) so the change is captured in the scraper image in DockerHub.

### Something is amiss with metadata

Metro performs a series of ETL tasks against its database. You can view the full pipeline [here](https://github.com/datamade/la-metro-dashboard/blob/master/dags/hourly_processing.py).

Failures the ETL pipeline might have a corresponding issue [in the `la-metro-councilmatic` Sentry project](https://sentry.io/organizations/datamade/issues/?project=2131912), however sometimes steps run without failing but don't generate the desired result. Read on for more on each step of the pipeline, plus past failures and their resolutions.

#### `refresh_pic`

**Where it lives:** [Link](https://github.com/datamade/django-councilmatic/blob/2.5/councilmatic_core/management/commands/refresh_pic.py)<br />
**What is does:** Deletes [cached documents](https://github.com/datamade/property-image-cache) for recently updated bills and events

**Past issues:**

- [Cached event agenda was out of sync with Legistar](https://github.com/datamade/la-metro-councilmatic/issues/443). We have since updated the logic for which documents to remove from the cache, so this error should be resolved, but the linked issue contains instructions for resolving this error manually, in case we see a regression.

#### `compile_pdfs`

**Where it lives:** [Link](https://github.com/datamade/la-metro-councilmatic/blob/master/lametro/management/commands/compile_pdfs.py)<br />
**What it does:** Notifies the [`metro-pdf-merger`](https://github.com/datamade/metro-pdf-merger) of new documents that need to be merged into a bill or event packet

**Past issues:**

- [Sometimes the worker fails to merge documents, resulting in missing packets](https://github.com/datamade/la-metro-councilmatic/issues/476). There should be a corresponding error for this [in the `metro-pdf-merger` Sentry project](https://sentry.io/organizations/datamade/issues/?project=155211), however the project is pretty noisy, so you can shell into the server (`metro-pdf-merger.datamade.us`) and tail or grep the worker logs to double check.
- [The worker PDF merger has died mysteriously](https://github.com/datamade/metro-pdf-merger/issues/19).

#### `convert_attachment_text`

**Where it lives:** [Link](https://github.com/datamade/django-councilmatic/blob/2.5/councilmatic_core/management/commands/convert_attachment_text.py)<br />
**What it does:** Extracts text from bill attachments for indexing

**Past issues:**

N/A

#### `update_index`

**Where it lives:** [Link](https://django-haystack.readthedocs.io/en/master/management_commands.html#update-index)<br />
**What it does:** Updates the search index

**Past issues:**

- [Failures to update the index fail silently](https://github.com/datamade/la-metro-councilmatic/issues/535). We have updated the Haystack config to raise Solr errors immediately, and we've also increased the heap space allowed to the production Solr instance, so this should be taken care of. If Solr errors recur, and you see log messages about heap space, shell into the Councilmatic server and restart the production Solr instance: `sudo docker restart lametro-production-solr`. Then, switch over to the application directory, and rebuild the index!

#### `data_integrity`

**Where it lives:** [Link](https://github.com/datamade/django-councilmatic/blob/2.5/councilmatic_core/management/commands/data_integrity.py)<br />
**What it does:** Verifies that the search index and Councilmatic database contain the same number of board reports

**Past issues:**

- Removing data from the database, without removing it from the search index, will cause this command to fail. Likewise, if board reports are indexed, but are then toggled to private, they won't be removed from the search index, also causing this command to fail. If you are seeing this error, see [our documentation on Commands to know](https://github.com/datamade/la-metro-councilmatic/wiki/Commands-to-know) for the command on how to rebuild the index. This should take around five minutes.
- Scrapes and indexing happen independently of each other, so sometimes new bills are added while indexing happens, causing an exception to be raised. In general, it's good practice to wait for this exception to be raised twice before taking action.

## Inspecting data and logs

### More on Airflow

The Metro data pipeline, both scrapes and management commands to perform subsequent ETL, are scheduled and run by our Metro Airflow instance, located at https://la-metro-dashboard.datamade.us. Consult the DataMade LastPass for login credentials. (Search `metro-support@datamade.us` in our shared folder!)

The dashboard lives on GitHub, here: https://github.com/datamade/la-metro-dashboard

Apache maintains thorough documentation of [core concepts](http://airflow.apache.org/docs/stable/concepts.html), as well as [navigating the UI](http://airflow.apache.org/docs/stable/ui.html). If you've never used Airflow before, these are great resources to start with!

### View an entity in the Councilmatic database

#### Find the `ocd_id` of the problematic Bill, Event, Person, or Committee

Every detail page logs the `ocd_id` to the console (or in the source view). Let's walk through an example. Visit the page for the [November 2018 Finance, Budget and Audit Commitee meeting](https://boardagendas.metro.net/event/finance-budget-and-audit-committee-8bffd562963b/), and open the console. You should see its OCD ID.

[[https://github.com/datamade/la-metro-councilmatic/raw/master/lametro/static/images/wiki/open_console.png]]

#### Retrieve the entity in the Django shell

Shell into a running instance of LA Metro Councilmatic using either the Heroku CLI:

```bash
heroku login
heroku ps:exec --app=lametro-councilmatic-staging
```

or Heroku's web-based console:

<img width="717" alt="Screenshot 2024-08-06 at 1 34 59 PM" src="https://github.com/user-attachments/assets/5ba3ff96-0b26-4447-9683-5d59521ec9b7">

with `python manage.py shell`.

Retrieve the problematic entity using its OCD ID.

```python
# In the Django shell
>>> from lametro.models import *
>>> entity = LAMetroEvent.objects.get(id='ocd-event/2a4ba1a2-633e-4a6e-ba52-d6c20b1555c7')
```

You can use the same ORM query to retrieve any entity. Simply swap out `LAMetroEvent` for the correct model and, of course, update the OCD ID.

| Entity | Model |
| -- | -- |
| Person | LAMetroPerson |
| Committee | LAMetroOrganization |
| Bill | LAMetroBill |
| Event | LAMetroEvent |

#### View useful information

Assuming you have retrieved the entity as illustrated in the previous step, you can view its last updated date like this:

```python
>>> entity.updated_at
datetime.datetime(2020, 3, 25, 0, 47, 3, 471572, tzinfo=<UTC>)
```

You can also view its sources like this:

```python
>>> import pprint
>>> pprint.pprint([(source.note, source.url) for source in entity.sources.all()])
[('api', 'http://webapi.legistar.com/v1/metro/events/1384'),
 ('api (sap)', 'http://webapi.legistar.com/v1/metro/events/1493'),
 ('web',
  'https://metro.legistar.com/MeetingDetail.aspx?LEGID=1384&GID=557&G=A5FAA737-A54D-4A6C-B1E8-FF70F765FA94'),
 ('web (sap)',
  'https://metro.legistar.com/MeetingDetail.aspx?LEGID=1493&GID=557&G=A5FAA737-A54D-4A6C-B1E8-FF70F765FA94')]
```

Events have Spanish language sources (e.g., "api (sap)"), as well. In initial debugging, focus on the "api" and "web" sources – by visiting these links and checking that the data in Legistar appears as expected.

**Pro-tip:** If you are using iTerm2 on a Mac, hold down the command key to convert URLs into hyperlinks. Saved you a copy/paste!

### Inspect the scraper logs

**🚨 Note:** The timestamps in the scraper logs are in Chicago local time!

If you have reason to believe the scrape has failed, but you don't see an exception in Sentry, you can make double sure by consulting the logs for the scraping DAGs [in the dashboard](https://la-metro-dashboard.datamade.us).

#### Confirming the scrape ran

To confirm the scrape ran, click the name of a DAG to pull up the tree view, which will display the status of the last 25 DAG runs.

![windowed_bill_scraping DAG tree view](https://i.imgur.com/9NDdEpy.png)

Note that the scraping DAGs employ [branch operators](https://airflow.apache.org/docs/stable/concepts.html?highlight=branch#branching) to determine what kind of scraping task to run. Be sure to look closely to verify that the task you're expecting is green (succeeded), not pink (skipped).

#### Verifying whether an error occurred

The dashboard has DAGs corresponding to the full overnight scrape, windowed scrapes, fast full scrapes, and hourly processing. To view the logs associated with tasks in a particular DAG, click the name of the DAG to go to the Tree View, which shows you the last 24 runs of the DAG. Then, click the box associated with the task for which you'd like the view the logs. This will pop open a window containing, among other things, a link to the logs. Click the link to view the logs!

![View the logs for the most recent `convert_attachment_text` run](https://i.imgur.com/MSTc4O0.gif)

If there has been an error, the logs for the implicated task should contain something like this:

```
import memberships...
Traceback (most recent call last):
  File "/home/datamade/.virtualenvs/opencivicdata/bin/pupa", line 8, in <module>
    sys.exit(main())
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/cli/__main__.py", line 68, in main
    subcommands[args.subcommand].handle(args, other)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/cli/commands/update.py", line 278, in handle
    return self.do_handle(args, other, juris)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/cli/commands/update.py", line 329, in do_handle
    report['import'] = self.do_import(juris, args)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/cli/commands/update.py", line 216, in do_import
    report.update(membership_importer.import_directory(datadir))
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/importers/base.py", line 197, in import_directory
    return self.import_data(json_stream())
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/importers/base.py", line 234, in import_data
    obj_id, what = self.import_item(data)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/importers/base.py", line 258, in import_item
    obj = self.get_object(data)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/pupa/importers/memberships.py", line 36, in get_object
    return self.model_class.objects.get(**spec)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/django/db/models/manager.py", line 82, in manager_method
    return getattr(self.get_queryset(), name)(*args, **kwargs)
  File "/home/datamade/.virtualenvs/opencivicdata/lib/python3.5/site-packages/django/db/models/query.py", line 412, in get
    (self.model._meta.object_name, num)
opencivicdata.core.models.people_orgs.MultipleObjectsReturned: get() returned more than one Membership -- it returned 2!
Sentry is attempting to send 1 pending error messages
Waiting up to 10 seconds
Press Ctrl-C to quit
05/02/2020 00:40:09 INFO pupa: save jurisdiction New York City as jurisdiction_ocd-jurisdiction-country:us-state:ny-place:new_york-government.json
05/02/2020 00:40:09 INFO pupa: save organization New York City Council as organization_62bd3c8a-8c37-11ea-b678-122a3d729da3.json
05/02/2020 00:40:09 INFO pupa: save post District 1 as post_62bdb9c6-8c37-11ea-b678-122a3d729da3.json
```

The timestamps at the bottom correspond to the scrape _after_ the error occurred, so you can use them to determine when the broken scrape occurred and whether it's relevant to the missing data.

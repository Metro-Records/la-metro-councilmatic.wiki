# Debugging data issues

### DON'T PANIC!

Many issues can arise in the Metro galaxy, from the shallowest part of the frontend to the deepest depths of the backend. However, these issues generally fall into [two broad categories](#categories-of-failure):

- [Data is missing](#data-is-missing)
- [Data is incorrect](#data-is-incorrect)
- Appendices
    - [View an entity in the Councilmatic database](#view-an-entity-in-the-councilmatic-database)
    - [Inspect the scraper logs](#inspect-the-scraper-logs)

## Categories of failure

This section expounds on common culprits in our two categories of failure: missing data and incorrect data. The culprits are ordered from most to least likely, therefore we suggest moving through each section in order, until you identify the issue.

### Data is missing

#### Scrape failures

Our scrapers are brittle by design, i.e., they will generally fail if they try to ingest data that is formatted incorrectly. If there has been a scrape failure, there should be a corresponding exception in [the `scrapers-us-municipal` project Sentry](https://sentry.io/organizations/datamade/issues/?project=56420).

Common exceptions include `OperationalError`, which indicates that something went awry with the database (e.g., not enough disk space) and `ScraperError`, which indicates a particular issue with the one of the scrapers.

If there is not an error in Sentry, or in the scraper logs, then the scrape ran.

#### Scraping collisions

Most support issues in recent memory have had to do with data failing to appear because [our regularly scheduled full scrape has prevented the fast full scrapes from running at the top of every hour](https://github.com/datamade/scrapers-us-municipal/issues/38). We have stopped running the full scrape on Fridays (that is, [early Saturday morning in UTC time](https://github.com/datamade/scrapers-us-municipal/pull/50)) to mitigate this class of issue.

You can verify that scrapes are running by searching the system log on the OCD server:

```bash
ssh ubuntu@ocd.datamade.us
grep CRON /var/log/syslog | grep metro
```

On Fridays, you should _not_ see a line like `CMD (/usr/bin/flock /tmp/metrobills.lock /usr/bin/flock /tmp/metroevents.lock $APPDIR/scripts/lametro/full-scrape.sh >> /tmp/lametro.log)`.

TKTKTK: If you see a full scrape running on Friday, you can run a smaller scrape manually. Use a separate data directory so you don't clobber the data from the full scrape.

#### Inaccurate timestamps in the Legistar API

If the scrapes are running, by far the most common source of issues is the scraper failing to capture changes to a bill or event. The root issue is that we rely on timestamps that should indicate an update to determine which bills and events to scrape. In reality, these timestamps do not always update when a change is made to an event or bill in Legistar. We have a couple of strategies to get around this:

1. During [the Friday support window](https://github.com/datamade/scrapers-us-municipal/blob/013994235c91003acffafddf998847b161f369dd/scripts/la-metro-crontask#L38-L55), we scrape all events and bills at the top of every hour.
2. When we run windowed scrapes, we scrape all events and bills with timestamps within _or after_ the given window. This is because upcoming events and bills are the ones that are most likely to change. For example, a scrape with a one-hour window will scrape any events that have changed in the past hour, plus any events with a future start date. Here is [a complete list of the timestamps we consider](https://docs.google.com/document/d/1LjZ61g4s-eiP-aWo4GVoOv27SF7iZ8npLV6Gg9b_BsI/edit?usp=sharing) when scraping events and bills.

TKTKTK: View the entity, see when it was last scraped, check against the timestamps in Legistar, potentially trigger a broader (or targeted scrape). This _should no longer be an issue_, but is something to bear in mind until we increase confidence that our strategies are effectively mitigating this problem.

#### Deeper problems

If the scrapes are running as expected, but data is missing, then there is a deeper issue. A good first question: What are the most recent changes in the scraper codebase? Could this have caused unusual behavior?

The scrapers work through the cooperation of several repos, and the bug fix may require investigating one or more of these repos. [`datamade/scrapers-us-municipal/tree/master/lametro`](https://github.com/datamade/scrapers-us-municipal/tree/master/lametro) contains Metro-specific code for the Bill, Event, and People scrapers. The Metro scrapers inherit from the LegistarScraper and LegistarAPIScraper defined in [`opencivicdata/python-legistar-scraper/tree/master/legistar`](https://github.com/opencivicdata/python-legistar-scraper/tree/master/legistar). All scrapers depend on [the `pupa` framework](https://github.com/opencivicdata/pupa) for scraping and importing data using the OCD standard. Most likely, the bug resides in the Metro or python-legistar scrapers, but in exceptional cases, the bug may originate in `pupa`.

### Data is incorrect

#### Legistar

Data issues can occur when the Legistar API or web interface displays the wrong information. This generally happens with Metro staff enters information that is incorrect.

TKTKTK: View the entity, check against its sources, notify Metro if the source data is wrong.

#### Scrapers

(`pupa`, our scraping framework, [doesn't know how to identify information that has been deleted](https://github.com/opencivicdata/pupa/issues/295).) Sometimes, we scrape information that Metro later removes. If this happens, follow [this gist](https://gist.github.com/reginafcompton/2cb4d690c0253a22305929a334753959) to learn about how to safely delete data from the OCD API and Councilmatic database.

#### Metro front end

Sometimes, there is not a problem with the data, but rather there is an error in how it is displayed in the Metro Councilmatic instance. This class of issues is generally very rare. Some examples include:

- tk
- tk
- tk

You can work through this by, first, examining the output of the view code, and then, inspecting how the templates deal with the data. Again, be sure to ask: what are the most recent changes, and could they have affected the health of the code?

## Inspecting data and logs

### View an entity in the Councilmatic database

#### Find the `ocd_id` of the problematic Bill, Event, Person, or Committee

Every detail page logs the `ocd_id` to the console (or in the source view). Let's walk through an example. Visit the page for the [November 2018 Finance, Budget and Audit Commitee meeting](https://boardagendas.metro.net/event/finance-budget-and-audit-committee-8bffd562963b/), and open the console. You should see its OCD ID.

[[https://github.com/datamade/la-metro-councilmatic/raw/master/lametro/static/images/wiki/open_console.png]]

#### Retrieve the entity in the Django shell

Shell into the Metro server and open a Django shell.

```bash
ssh ubuntu@boardagendas.metro.net
sudo su - datamade
cd lametro
source ~/.virtualenvs/lametro/bin/activate
python manage.py shell
```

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

If you have reason to believe the scrape has failed, but you don't see an exception in Sentry, you can make double sure by searching the scraper logs for errors. Shell into the OCD server, then search for exceptions, like so:

```bash
ssh ubuntu@ocd.datamade.us  # It can take a moment to connect - be patient!
grep -i sentry -B 25 -A 5 /tmp/lametro.log
```

If there has been an error, `grep` should return results that look something like this:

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

# Phoenix Open Data Pipeline

[Explore the data](https://dispatch-calls-for-service.up.railway.app/) · [API docs](https://dispatch-calls-for-service.up.railway.app/docs) · [Latest run](https://dispatch-calls-for-service.up.railway.app/pipeline/status)

I built this to see what kinds of calls the City of Phoenix gets and how often they come in. You can pick a date range, compare call types, and look through individual dispatch records.

The part I spent the most time on was figuring out what happens when a download stops halfway through. If I run it again, am I going to have two copies of every call I already saved?

![Phoenix data explorer showing daily call counts, common call types and recent pipeline runs](docs/screenshot.png)

## Why I cared about rerunning it

In my work as a direct care worker, I've seen an electronic visit verification system lose a session. What bothered me was how hard it was to tell what had been saved and what I needed to do over.

I wanted to work through that problem with public data. I used the City of Phoenix's Calls for Service dataset. The city publishes locations at the hundred-block level.

## How a run works

1. APScheduler starts a run once a day at the configured hour in Phoenix time. The app writes a `running` entry to `pipeline_runs` before it starts downloading anything.
2. I request the newest records first from the city's CKAN API. The client works through one page at a time and stops at the lookback cutoff. By default, it looks back 21 days and fetches at most 100 pages. The HTTP client has a 30-second timeout.
3. Pydantic checks the incoming records. I convert Phoenix timestamps to UTC for storage and use the incident number as the unique key in PostgreSQL. If that incident already exists, the database updates the row.
4. The app records the outcome and record count. Each run has an ID so I can match the database entry to its logs.

That last part helps when the process crashes. If a run started but never wrote a final status, I still have a record of when it started.

## A few things I got wrong

**I started with the wrong API.** I planned around Socrata. When I checked the city's portal, it turned out to be CKAN. I also had to check that the resource supported row-by-row queries before I could use `datastore_search`.

**I was holding too much data in memory.** The dataset had over 400,000 records, and I was loading the whole thing before processing it. I switched to fetching pages and looking back over recent calls. A page limit gives me a stopping point if the feed keeps growing. Fetching newest first matters because otherwise I could hit that limit before I ever got to today's calls.

**The chart was a day ahead of me.** A call at 6 p.m. in Phoenix is already on the next UTC day. I still store timestamps in UTC, but I group the chart by Phoenix calendar day. I also use the latest record on file to set the default date range. Otherwise the page could look empty when the city's feed was a few days behind.

## Where to look

| Route | What I use it for |
|---|---|
| `/` | Browse the React and TypeScript explorer |
| `/records` | Filter calls by date and page through the results. The `X-Has-More` header tells you whether to request another page. |
| `/pipeline/status` | Check the latest run |
| `/pipeline/runs` | Compare recent runs, including failures |
| `/stats/*` | Get the summaries behind the charts |

## Run it locally

You'll need Docker, Python 3.11 or newer, and Node.js 20 or newer. Start in the project folder. These commands use PowerShell.

Create a local `.env` first. Set `POSTGRES_PASSWORD` and use the same password in `DATABASE_URL`. Match the database name, user, and published port in [docker-compose.yml](docker-compose.yml). Set `CKAN_BASE_URL` and `RESOURCE_ID` for the city's Calls for Service resource, and `INGEST_LIMIT` for the page size. See [app/config.py](app/config.py) for the schedule and other settings.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
docker compose up -d postgres
```

Once PostgreSQL is ready, run the migrations and start FastAPI.

```powershell
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

In a second terminal, start in the same project folder and run the frontend.

```powershell
Set-Location frontend
npm ci
npm run dev
```

Open [the explorer](http://localhost:5173) or [the local API docs](http://localhost:8000/docs).

## How I test it

One of the first things I checked was whether loading the same records twice increased the row count. The tests also cover pagination, the scheduler, and the API. GitHub Actions runs the suite against PostgreSQL 15 after applying the migrations.

With a local test database configured and migrated, run `.\.venv\Scripts\python.exe -m pytest -q` from the project folder.

## What I'd change next

A correction to a call outside the lookback window can go unnoticed. I'd add a way to reload a specific date range. I'd also add a limited number of retries for temporary errors from the city portal. Right now a timeout can end the run.

## How I used AI

I wrote the ingestion pipeline, database layer, tests, CI workflow, and deployment setup. I used Claude to help build the frontend explorer and the four `/stats` endpoints.

---

**Jose** · Arizona State University<br>
B.S. Computer Science · Software Engineering<br>
Expected graduation 2028

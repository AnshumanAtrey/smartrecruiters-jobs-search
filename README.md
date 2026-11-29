# SmartRecruiters Jobs Scraper & API - Remote, Last 24 Hours

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartRecruiters%20Jobs&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fsmartrecruiters-jobs-search) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [SmartRecruiters Jobs Scraper & API - Remote, Last 24 Hours](https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/smartrecruiters-jobs-search` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

SmartRecruiters jobs scraper and API: search the career sites of 2,900+ companies on SmartRecruiters (careers.smartrecruiters.com and jobs.smartrecruiters.com) at once, live, and get each job's title, company, location, remote, hybrid or onsite, job type, department, exact posting time and link, newest first. Turn on full details for the description, the pay with its period, the reference number and the city, region and country.

Use it as a SmartRecruiters jobs API, a careers.smartrecruiters.com scraper or a daily job feed from the Apify Console, the Apify API, Python, JavaScript, n8n, Make or an AI agent, and export JSON, CSV or Excel. It is the `site:careers.smartrecruiters.com` Google dork done at the source, with the fields a search result cannot give you. Available as an [Apify Actor](https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access). $0.0025 per job, $0.0035 with full details, no start fee, no login, no API key.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card. That covers 2,000 jobs, or about 1,400 with full details.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartRecruiters%20Jobs&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fsmartrecruiters-jobs-search) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=smartrecruiters-jobs-search&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9zbWFydHJlY3J1aXRlcnMtam9icy1zZWFyY2gifQ%3D%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=smartrecruiters-jobs-search&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9zbWFydHJlY3J1aXRlcnMtam9icy1zZWFyY2gifQ%3D%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=smartrecruiters-jobs-search&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fsmartrecruiters-jobs-search%22%7D)

**All 18 job boards at once:** [Add Global Job Search to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Global%20Job%20Search&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fglobal-job-search-api): one connector to [Global Job Search API](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access), which searches this board and 17 more in one run, worldwide and remote, newest first, each job once.

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install smartrecruiters-jobs-search --marketplace AnshumanAtrey/smartrecruiters-jobs-search` (the tool plus a skill with the plan below), or `claude mcp add --transport http smartrecruiters-jobs-search "https://mcp.apify.com?tools=anshumanatrey/smartrecruiters-jobs-search"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add smartrecruiters-jobs-search --url "https://mcp.apify.com?tools=anshumanatrey/smartrecruiters-jobs-search"`, then `codex mcp login smartrecruiters-jobs-search`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"smartrecruiters-jobs-search","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/smartrecruiters-jobs-search"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/smartrecruiters-jobs-search`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/smartrecruiters-jobs-search` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/smartrecruiters-jobs-search`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/smartrecruiters-jobs-search` by its ID

**[3] → Paste this prompt** and attach your resume:

```text
Find me jobs on SmartRecruiters with SmartRecruiters Jobs (anshumanatrey/smartrecruiters-jobs-search).
1. Read my resume closely. Write out the job titles I fit, 5 to 10 search terms (titles and their synonyms), the cities or countries I want, remote or onsite, and full-time, part-time or contract. Ask about anything unclear, then wait for my OK.
2. After my OK, run ONE search with all the terms together, posted in the last 30 days, up to 100 jobs. No test runs, no repeats.
3. Fetch every job the run returns, not just the first page, and show them all: I pay for each one. Rank them by fit with my resume, best first: title, company, location, remote or onsite, salary if listed, date posted, apply link, and one line on why it fits.
```

Pay per event: $2.50 per 1,000 jobs, or $3.50 per 1,000 with full details.

✅ You do not need to know the companies · ✅ Years-old postings stay out · ✅ Test postings stay out · ✅ Companies that SmartRecruiters' own job search leaves out

| Actor | Users, 30 days | Per job | Start fee | Covers |
|---|---|---|---|---|
| fantastic-jobs/career-site-job-listing-api | 1,632 | $0.012 | $0.01 | 58 ATS from its own database; `smartrecruiters` is one filter |
| fantastic-jobs/career-site-job-listing-feed | 282 | $0.0025 | $0.10 | The same database as a feed |
| hirebase/job-search | 137 | $0.005 | $0.001 | 80+ ATS from its own index; SmartRecruiters is one platform filter |
| jobo.world/ats-jobs-api | 134 | $0.004 | $0.00005 | 150+ platforms from its own index; SmartRecruiters is one source |
| bovi/greenhouse-lever-ashby-job-scraper | 100 | $0.0015 | $0.00005 | 6 ATS, the companies you name or 4 preset lists |
| This actor | new | $0.0025 | none | SmartRecruiters only, 2,917 career sites read live, no IDs needed |

[Full comparison of 14 actors, and where others are cheaper ↓](#how-does-the-price-compare-with-other-smartrecruiters-scrapers)

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/smartrecruiters-jobs-search/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

- **Searches 2,917 career sites of 2,907 companies at once**: 222,729 open jobs in 198 countries on 2026-11-03, at companies such as Bosch, ServiceNow, LinkedIn, Domino's, Accor, H&M, Deloitte, Canva, Ubisoft and Delivery Hero.
- **One keyword is enough.** Type a job title and press Start. Leave the form empty for the newest jobs of every kind.
- **Newest first, read live.** Every job comes from SmartRecruiters at the moment of your run, dated to the millisecond, not from a stored copy.
- **Fresh jobs in volume.** 8,406 jobs were posted on these career sites in the 24 hours before a count on 2026-11-03, and 36,138 in 7 days.
- **Filters that take what people type.** Germany, EMEA, Remote, part time, last 24 hours, or a pasted Google dork such as `site:careers.smartrecruiters.com/BoschGroup intext:software`.
- **Pay and full descriptions when you want them.** Full details add the job ad, the pay with its period when the company publishes it, the reference number and the place.
- **Checks job links.** Paste links and each comes back open, closed or not found.

## How is it different from other SmartRecruiters scrapers?

- **You do not need to know the companies.** SmartRecruiters publishes no list of its customers, and 67 of the 124 Store actors with SmartRecruiters in their name or title will not start without a company ID, link or board (2026-11-02). This actor carries a list of 2,917 career sites built from SmartRecruiters' own company search, web archives and public job data, so one keyword covers them all and finds companies you had never heard of.
- **Years-old postings stay out.** SmartRecruiters keeps a job open until its company closes it, and many never do: on 2026-11-03, 9,626 career sites had posted nothing for two years yet still listed 179,872 jobs as open, 129,611 of them on sites whose newest job was from 2017. A search leaves those sites out; name such a company and it is read, with each job's real date.
- **Test postings stay out.** Sandbox, test and demo accounts post tests, templates and copies of real jobs. On 2026-11-03, 46 such accounts held 3,714 postings, and 748 more on 33 real career sites were titled as tests, such as Pilot Flying J's `(J_SYNC_TEST)Deli Baker`. A search leaves them out, so you never pay for one.
- **Companies that SmartRecruiters' own job search leaves out.** The cross-company search on jobs.smartrecruiters.com answers with only the newest 100 jobs of a query, and 1,387 career sites with open jobs were missing from its company list on 2026-11-02, 617 of them among the 2,917 this actor searches. AbbVie (1,855 jobs on 2026-11-03) and the City of New York (1,397) are two of them, and this actor reads both.
- **The real posting date, to the millisecond.** Each job's date is the instant its own page gives Google as datePosted (11 of 11 pages checked), so the last 24 hours means 24 hours.
- **A place is where the job is.** Some companies file an office under a continent: Turner & Townsend lists Amsterdam under "Europe". This actor reads that as Amsterdam, Netherlands, so a search for Germany does not return it.
- **Company IDs in any capitals.** BoschGroup and boschgroup read the same career site, and a name such as Bosch Group finds each of its career sites on the list.
- **A failed read costs nothing.** You pay per delivered row.

## When should I use it?

- **Job seekers and job boards:** the newest jobs at large employers in Europe, the US and beyond, filtered by place, remote work and job type, on a daily schedule.
- **Recruiters and sourcing teams:** see who is hiring for a role across 2,900+ companies on SmartRecruiters, and where.
- **Sales and market research:** a company's open jobs show where it is growing, by department and by country.
- **Data teams and AI agents:** one clean, stable feed of SmartRecruiters jobs through the API or MCP.

## How much does it cost to scrape SmartRecruiters jobs?

Pay per event: $2.50 per 1,000 jobs, or $3.50 per 1,000 with full details. Apify's free $5 monthly credit covers 2,000 jobs, or about 1,400 with full details. Platform usage is included, and there is no start fee or monthly fee.

| Event | Price | When it is charged |
|---|---|---|
| Job | $0.0025 | One saved job, and one checked link that is closed or not found |
| Job with details | $0.0035 | One saved job with full details on |

SmartRecruiters Jobs Scraper's Apify Store header, "from $2.00 / 1,000 jobs", shows the lowest discount-tier price: the GOLD price. FREE and BRONZE users (Apify's Free and Starter plans) pay the base price in the table, $0.0025 a job and $0.0035 with details; SILVER (Scale) pays 10% less, $0.00225 and $0.00315; GOLD (Business) and above pay 20% less, $0.002 and $0.0028. There is no start fee, so the job price is the whole cost on every plan.

| Job (Free and Starter price) | Cost |
|---|---|
| 100 newest jobs | $0.25 |
| 100 jobs with full details | $0.35 |
| 1,000 jobs | $2.50 |
| Every job posted in one day (8,406 on 2026-11-03) | $21.02 |

Number of jobs (`maxJobs`) sets the most a run can cost, and a run stops at its spending limit with a message saying so.

## How does the price compare with other SmartRecruiters scrapers?

Every actor on the Apify Store whose listing says it reads SmartRecruiters jobs and that had 20 or more users in the last 30 days, or 3 or more with SmartRecruiters in its title, ordered by those users. Found on 2026-11-02 by reading the 1,207 job listings that name SmartRecruiters among the 2,705 actors returned by 36 Store searches; users and free-plan prices from each actor's record the same day.

| Actor | Users, 30 days | Per job | Start fee | Covers |
|---|---|---|---|---|
| fantastic-jobs/career-site-job-listing-api | 1,632 | $0.012 | $0.01 | 58 ATS from its own database; `smartrecruiters` is one filter |
| fantastic-jobs/career-site-job-listing-feed | 282 | $0.0025 | $0.10 | The same database as a feed |
| hirebase/job-search | 137 | $0.005 | $0.001 | 80+ ATS from its own index; SmartRecruiters is one platform filter |
| jobo.world/ats-jobs-api | 134 | $0.004 | $0.00005 | 150+ platforms from its own index; SmartRecruiters is one source |
| bovi/greenhouse-lever-ashby-job-scraper | 100 | $0.0015 | $0.00005 | 6 ATS, the companies you name or 4 preset lists |
| memo23/career-site-ats-jobs-api | 81 | $0.004 | $0.03 | 116 ATS, the companies you name |
| jobspipe/jobspipe-job-search | 61 | $0.00196 | none | Its own index of job boards and 12 ATS; `smartrecruiters` is one source |
| openclawai/career-site-ats-jobs-scraper | 47 | $0.0005 | none | 60+ ATS by its listing (34 named), the careers page or company name you give it |
| santamaria-automations/career-site-jobs-scraper | 23 | $0.001 | $0.001 | 42 ATS and job sites, the career-site links you give it |
| lergassy/jobs-api | 20 | $0.006 | none | Indeed, LinkedIn and 5 ATS; the SmartRecruiters boards you name. $0.0001 from 2026-11-13 |
| blackfalcondata/greenhouse-scraper | 6 | $0.00095 | $0.005 | 6 ATS, the board links you give it |
| pulsedata/career-page-jobs-scraper | 5 | $0.002 | none | 12 ATS, the board or careers-page links you give it |
| jobo.world/smartrecruiters-jobs-scraper-api | 5 | $0.004 | none | SmartRecruiters only, by keyword from its own index |
| memo23/smartrecruiters-scraper | 3 | $0.0009 | $0.025 | SmartRecruiters only, the company IDs you give it |
| This actor | new | $0.0025 | none | SmartRecruiters only, 2,917 career sites read live, no IDs needed |

Per job is each actor's main event; some charge more for extra data. Where others are cheaper: bovi, openclawai, santamaria-automations, blackfalcondata, pulsedata and memo23's SmartRecruiters actor cost less per job when you already know the companies, and jobspipe costs less per job across its sources. Where others do more: the multi-ATS actors cover many platforms in one run. The other 120 actors with SmartRecruiters in their name or title had 2 users or fewer each.

Left out although their listings name SmartRecruiters: factpipe/ats-jobs-feed (98 users), glitchbound/ats-jobs-scraper (63), jtpalms/ats-jobs-index (60) and conserving_celerytop/live-career-page-jobs-api (55) say they do not read it, and kaix/linkedin-jobs-scraper (174) reads it only to enrich jobs found on LinkedIn.

## Which inputs does it take?

Nothing is required. Type a job title and press Start, or press Start with the form empty.

| Field | What it does |
|---|---|
| Job titles to find (`searchTerms`) | One per line. A job matches when its title has every word, with or without accents. SmartRecruiters' own search finds the words, so frontend and front end find different jobs: add both lines to get both. A pasted Google dork or SmartRecruiters link works too |
| Where the job is (`location`) | A city, state, country or region: London, United States, Germany, EMEA. Remote asks for remote jobs |
| Remote or onsite (`workType`) | remote, hybrid or onsite: remote and hybrid as the company flagged them, every other job onsite |
| Posted in the last (`postedWithin`) | 24 hours, 3 days, 7 days, 30 days, any time, or your own period such as 48 hours |
| Number of jobs (`maxJobs`) | How many, newest first: 100 by default, 0 for every match |
| Only new jobs (`onlyNewJobs`) | On: a run again returns only jobs no earlier run of it delivered, so a schedule never gets or pays for a job twice. Off by default |
| Full details (`includeDetails`) | Adds the description as text and HTML, pay with its currency and period, the reference number, city, region, country and country code |
| Leave out words (`excludeTerms`) | Drops jobs whose title has these words, such as senior or intern |
| Job type (`employmentType`) | full-time, part-time, contract or intern, the four job types SmartRecruiters jobs carry (its Casual counts as part-time): temporary or seasonal finds nothing |
| Match descriptions (`searchDescriptions`) | Finds your words in the description too, not only the title |
| Only these companies (`companies`) | A name (Bosch Group), the company ID (BoschGroup) or a SmartRecruiters link. Empty searches every company on the list |
| Job links to check (`jobUrls`) | Paste job links, smrtr.io short links included, to check whether they are still open, instead of searching |

Example input:

```json
{
  "searchTerms": ["software engineer"],
  "location": ["Germany", "United States"],
  "postedWithin": "30 days",
  "maxJobs": 100
}
```

## What does the output look like?

One row per job, newest first. These rows are from run T1JjpjZvjP6XS2NFm on Apify on 2026-11-03 (build 1.0.1), which searched every company for software engineer in 41 seconds and saved the 100 newest of at least 707 matching jobs at 222 companies. Five of them:

| Job title (`title`) | Company name (`company`) | Job location (`location`) | Remote or onsite (`workType`) | Job type (`employmentType`) | Posted on (`postedAt`) |
|---|---|---|---|---|---|
| Senior Staff Software Engineer, JavaScript Runtime & Compilers | ServiceNow | San Diego, California, United States | remote | full-time | 2026-11-02 |
| Staff Software Engineer, Reliability | LinkedIn | Mountain View, CA, United States | hybrid | full-time | 2026-11-02 |
| Software Engineer - AI Platform (Hybrid) | AbbVie | North Chicago, IL, United States | hybrid | full-time | 2026-11-02 |
| Software Engineer Graduate | Bosch Group | Nuneaton, England, United Kingdom | onsite | full-time | 2026-11-02 |
| Software Engineer Android | Delivery Hero | Montevideo, Uruguay | hybrid | full-time | 2026-11-02 |

One row as JSON:

```json
{
  "title": "Senior Staff Software Engineer, JavaScript Runtime & Compilers",
  "company": "ServiceNow",
  "location": "San Diego, California, United States",
  "workType": "remote",
  "employmentType": "full-time",
  "department": "Engineering, Infrastructure and Operations",
  "salary": null,
  "postedAt": "2026-11-02T20:23:23.631Z",
  "jobUrl": "https://jobs.smartrecruiters.com/ServiceNow/744000159234126-senior-staff-software-engineer-javascript-runtime-compilers",
  "applyUrl": "https://jobs.smartrecruiters.com/ServiceNow/744000159234126-senior-staff-software-engineer-javascript-runtime-compilers?oga=true",
  "status": "open",
  "platform": "smartrecruiters",
  "companySlug": "ServiceNow",
  "jobId": "744000159234126",
  "checkedAt": "2026-11-03T09:11:15+00:00"
}
```

Full details add `description`, `descriptionHtml`, `reference`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `city`, `region`, `country` and `countryCode`, and fill `salary` when the company publishes pay, such as `USD 37 - 60.98 an hour` for a registered nurse at Northwestern Memorial Healthcare. A run also writes an `OUTPUT` record: how many career sites were read, how many jobs were saved, the matching jobs it counted while reading, and any notes on how your input was read.

## How fast is it?

Every career site in about 40 seconds at the default 2 GB of memory: the example input, software engineer across every company, took 40.7 s on Apify (run T1JjpjZvjP6XS2NFm, 2026-11-03, 100 newest jobs). At 1 GB the same search took 112 s, 2.8 times slower (run ffqkndjmBbL0rfgl8), so keep the default. The empty form reads the same pages: 107 s at 1 GB (run hx5pj1xNsf5tKA7YI), so it should take about 40 s at 2 GB.

Every search reads all 2,917 career sites, about 3,050 requests for an empty form or one keyword (3,070 and 2,999 in the runs above), because SmartRecruiters dates each job to the millisecond and the newest jobs can sit on any of them. Each keyword is its own pass over every site, so five keywords took 14,844 requests and 187 s in a local run. Requests are paced to 80 a second, below the rate at which SmartRecruiters starts refusing one address. Naming companies in Only these companies reads only those: Bosch Group took 5 requests. Full details add one request per saved job.

## Common questions

### How does it find the companies?

SmartRecruiters publishes no customer list, so SmartRecruiters Jobs Scraper's list of career sites is built the way the `site:careers.smartrecruiters.com` dork works, at the source: SmartRecruiters' own company search, the Wayback Machine, Common Crawl, freehire's public job data and a public GitHub list gave 15,969 candidates, each checked live on 2026-11-02, and every site found was checked again on 2026-11-03. 12,589 career sites had open jobs: the 2,917 that posted within two years are searched, and 46 sandbox, test and demo accounts are left out. An estimate from how much the sources overlap puts the sites found at 83 to 90% of all SmartRecruiters career sites with open jobs, holding 93 to 96% of their jobs, possibly less, because the sources are not independent. To search a company that is not on the list, type its name or paste its link into Only these companies.

### Why does a search leave some companies out?

SmartRecruiters keeps a job open until the company closes it, and many never do. On 2026-11-03, 9,626 career sites had posted nothing since 2024-11-03 yet still listed 179,872 jobs as open. A search skips those sites, so the newest jobs it returns are live ones, and each refresh of the list checks them again. It also skips sandbox, test and demo accounts, whose postings are tests and copies. Name such a company in Only these companies and it is read, with each job's real date.

### Why is there no pay on most rows?

SmartRecruiters' job list carries no pay, so SmartRecruiters Jobs Scraper adds pay only with full details on, from each job's own record: 15% of a sample of 2,000 jobs had pay on 2026-11-03, and 70 of the 100 newest nurse jobs in the United States in a run the same day. The period is the one the company states (year, month, week, day or hour). A maximum stated alone reads "up to", and a period nobody stated is never guessed.

### What does remote mean here?

In SmartRecruiters Jobs Scraper, remote and hybrid mean what the company flagged on SmartRecruiters: 4.8% of jobs are remote and 13.7% hybrid (2026-11-03). Every other job is onsite, SmartRecruiters' own third choice.

### Does it need a login or an API key?

SmartRecruiters Jobs Scraper needs no login and no API key: it reads SmartRecruiters' public Posting API, the one SmartRecruiters offers its customers for building their own career sites, and public jobs need no key there. You need only an Apify account.

### Does it work on Apify's free plan?

SmartRecruiters Jobs Scraper works on Apify's free plan, which pays the base price: $0.0025 a job, or $0.0035 with full details. The free $5 monthly credit pays for 2,000 jobs, or about 1,400 with full details. There is no start fee, so a small run costs only its rows.

### How often should I run it?

Running SmartRecruiters Jobs Scraper once a day keeps a job feed fresh: set Posted in the last (`postedWithin`) to 24 hours and Number of jobs (`maxJobs`) to 0 to get every job posted that day, 8,406 in the 24 hours before a count on 2026-11-03 ($21.02), or add a job title or place to narrow it. Set the run up under Schedules in Apify Console, and match rows on `jobId` to skip jobs you already have.

### How do I get every job of one company?

To get every open job of one company with SmartRecruiters Jobs Scraper, type the company's name in Only these companies (`companies`), such as Bosch Group, its company ID (BoschGroup, in any capitals) or its SmartRecruiters link, and set Number of jobs (`maxJobs`) to 0. Only its career sites are read: Bosch Group took 5 requests. A company that posted nothing in two years is read too when you name it.

### How do I check a list of job links?

SmartRecruiters Jobs Scraper checks whether SmartRecruiters job links are still open when you paste them into Job links to check (`jobUrls`), one per line, instead of searching. Links on jobs., careers. and www.smartrecruiters.com, API links and smrtr.io short links all work, with or without the title part. Each link comes back as one row, open with the job's fields, or closed or not found with its link, so 10 links come to $0.025.

### How do I call it from the API, Python, JavaScript, n8n or an AI agent?

SmartRecruiters Jobs Scraper runs from the Apify API, Python, JavaScript, n8n, Make or an AI agent over MCP. Each way uses your Apify token (Apify Console, Settings, API & Integrations) and takes the input as JSON keyed by the field names, such as `searchTerms` and `maxJobs`.

**API.** One call runs the actor and returns its rows. Apify stops that wait after 300 seconds: a search of every career site takes about 40 seconds, well inside it, but for a bigger run, such as every job (`maxJobs` 0), use a client below, which waits until the run ends.

```bash
curl -X POST "https://api.apify.com/v2/acts/anshumanatrey~smartrecruiters-jobs-search/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["software engineer"]}'
```

**Python** (`pip install apify-client`):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("anshumanatrey/smartrecruiters-jobs-search").call(run_input={"searchTerms": ["software engineer"]})
for row in client.dataset(run.default_dataset_id).iterate_items():  # apify-client 3+; on 2.x use run["defaultDatasetId"]
    print(row["title"], row["company"], row["location"], row["workType"], row["jobUrl"])
```

**JavaScript** (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const run = await client.actor('anshumanatrey/smartrecruiters-jobs-search').call({ searchTerms: ['software engineer'] });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const row of items) console.log(row.title, row.company, row.location, row.workType, row.jobUrl);
```

**n8n and Make.** In n8n, add the Apify node, pick Run an Actor and get dataset, choose this actor and paste the input JSON: the rows come out as n8n items. In Make, the Apify app's Run an Actor and Get Dataset Items modules do the same.

**AI agents (MCP).** Add `https://mcp.apify.com?tools=anshumanatrey/smartrecruiters-jobs-search` to your MCP client and sign in with Apify, or send `Authorization: Bearer <YOUR_APIFY_TOKEN>`. The agent gets this actor as a tool and sees every input field by its JSON key.

### Am I charged for closed jobs?

SmartRecruiters Jobs Scraper charges for a closed job only when you paste its link to check. A search returns open jobs only, and a pasted link that turns out closed or not found is one Job row, because it was checked and answered.

### Is it legal to use?

SmartRecruiters Jobs Scraper reads public job postings. You are responsible for how you use the data, including each site's terms and the privacy laws that apply to you.

## Limitations

- One place per job: SmartRecruiters stores one location for each posting, and its API gives no closing date.
- Pay comes only with full details, and about 6 jobs in 7 show none.
- Every search reads every career site on the list, so a filter that matches almost nothing, such as a rare place, reads every page of every site and takes several times longer than a normal search.
- Some large posters are staffing firms or job boards that post for other employers, such as Jobs for Humanity (2,823 jobs on 2026-11-03).
- The department field holds what the company typed: sometimes a person's name, or several teams joined by a vertical bar.
- Titles and descriptions come in the company's own language.
- The same job at the same place at one company is delivered once.
- A company that locked its job API, such as CHECK24, cannot be read and comes back as not found.
- The list of career sites was last checked on 2026-11-03. A company that joined later, or a quiet one that starts posting again, is searched when you name it, until the next refresh of the list.

## Who maintains it?

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)), who publishes a portfolio of data and OSINT actors on Apify Store. For a feature request or a bug, message [LinkedIn](https://linkedin.com/in/anshumanatrey) (fastest), open an issue on the GitHub repo, or write through [atrey.dev](https://atrey.dev).

## Sibling actors

| Actor | What it searches |
|---|---|
| [Ashby Jobs Scraper](https://apify.com/anshumanatrey/ashby-jobs-search?fpr=free-access) | Jobs from every company on Ashby (jobs.ashbyhq.com), searched live |
| [Cornerstone Jobs Scraper](https://apify.com/anshumanatrey/cornerstone-jobs-search?fpr=free-access) | Jobs from every company on Cornerstone (csod.com), searched live |
| [Workday Jobs Scraper](https://apify.com/anshumanatrey/workday-job-search?fpr=free-access) | Jobs from every company on Workday (myworkdayjobs.com), searched live |
| [Deel Jobs Scraper](https://apify.com/anshumanatrey/deel-jobs-search?fpr=free-access) | Jobs from every company on Deel ATS (jobs.deel.com), with pay |
| [Greenhouse Jobs Scraper](https://apify.com/anshumanatrey/greenhouse-jobs-search?fpr=free-access) | Jobs from every company on Greenhouse (boards.greenhouse.io), searched live |
| [Workable Jobs Scraper](https://apify.com/anshumanatrey/workable-job-search?fpr=free-access) | Jobs from every company on Workable, in one search |
| [Lever Jobs Scraper](https://apify.com/anshumanatrey/lever-jobs-search?fpr=free-access) | Jobs from 2,300+ companies on Lever (jobs.lever.co), searched live |

For the people behind a company: [LinkedIn Profile Finder](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) turns an email into a public LinkedIn profile.

## Documentation

- Apify Store: https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access
- GitHub: https://github.com/AnshumanAtrey/smartrecruiters-jobs-search (docs, API and MCP examples, issues)

## Last updated

2026-11-03 (version 1.0)

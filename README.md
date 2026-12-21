# Destava job search for AI agents

Search current job postings from companies' own career sites with your AI assistant. Free, and no account is needed
to search. [Destava for AI agents](https://destava.com/mcp/docs) has the details.

## Tools

All three are read-only.

- **search_jobs**: current postings for a role, skills and a place, up to 20 a call. Each carries the company's own
  link to apply, the day it was first seen, how often it was reposted, and level and pay where the company states them.
- **get_job**: one posting by its link or ID. Open or closed (within the last 30 days), its age, reposts, the places
  it names and a short excerpt.
- **watch_search**: a link that runs the same search every morning on your own Destava account. Nothing runs until
  you open it, sign in with Google and approve it.

Ask, for example: "Find AI engineer jobs in San Francisco posted this week."

## As a Claude plugin

This plugin is the Destava connector and a skill that tells Claude when to search, how to turn a request into the
search's fields, how to show each job with the company's own link, and that no daily search runs until you approve it.

**What it sends:** when Claude uses a tool, the search (what you're looking for, the place and the filters) or the
posting link asked about, to Destava. Never your conversation. The plugin runs no code on your
machine and stores nothing itself.

## Privacy

Destava records the query and your client's name, not who asked; our host's request logs keep network addresses for up
to 7 days. [Privacy Policy](https://destava.com/privacy) (section 8 covers searches and AI agents) ·
[Terms](https://destava.com/terms).

## About this repository

The service is run by Destava (Xprtis LLC) and is not open source; the files here are MIT licensed. Questions: ask@destava.com.

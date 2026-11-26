# Prevent separate forwards from creating the same work twice.

> I implemented meeting-level duplicate prevention in an email-to-Asana automation. The existing message-ID check could not recognize a second forward of the same meeting.

## What I built

I added a normalized project, title and meeting-date identity, parent reuse, action-item comparison, complete task pagination, and durable creation guards with a task-writer lock. Ambiguous cases are held for review.

## How I verified it

The deployment record lists nine unit tests and a task-stage integration test using temporary database tables and mocked Asana. Checks covered repeat forwards, paraphrased actions, new actions, next-day meetings and partial retries. The deployed package was downloaded and inspected.

## Recorded result

The controlled integration checks passed for repeat processing and partial retries. A non-processing Lambda smoke check returned HTTP 200. The guard was deployed without creating live test tasks.

## Scope and limits

No test emails or live Asana task creates were used in that deployment check. Missing dates, uncertain matches and uncertain create outcomes require review; this is not a claim that every possible duplicate is prevented.

Tools: Python / AWS Lambda / PostgreSQL / Microsoft Graph / Asana


[Portfolio](https://portfolee.me/) · [Contact](https://portfolee.me/contact/) · [Terms](https://portfolee.me/terms/) · [Privacy](https://portfolee.me/privacy/)

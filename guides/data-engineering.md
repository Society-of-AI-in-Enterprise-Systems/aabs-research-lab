# Data engineering and AI

*Put together for Robert, open to anyone. These are suggestions, not an assignment.*

**Your starting point:** SQL, data cleaning and industry data analytics.

Every AI project depends on clean, connected data. Data engineers build that. AI is now trying to do part of the job, and it struggles on real company data.

## Why now

On a test built from real company databases, [GPT-4o solved only about 10% of the tasks](https://spider2-sql.github.io/). Newer models do better, but messy real-world data is still the hard part.

## Top people to follow

| Who | Where | Why |
| --- | --- | --- |
| Matei Zaharia | UC Berkeley, Databricks | Created Apache Spark |
| Michael Stonebraker | MIT | Created Postgres and won computing's top prize |
| Joe Hellerstein | UC Berkeley | Data cleaning and data systems |
| Tao Yu | University of Hong Kong | His lab built the Spider tests, below |
| Joe Reis | Author | Co-wrote *Fundamentals of Data Engineering* |

## Schools leading this

UC Berkeley, MIT, Carnegie Mellon (free database lectures on YouTube) and Stanford. Close to home: UC Irvine and UCLA.

## Companies shaping it

- **Platforms:** Databricks, Snowflake, Google BigQuery.
- **Tools:** dbt Labs, Fivetran, Airbyte, Confluent.
- **Free and great to learn on:** DuckDB, Postgres.

## Read these first

1. [Spider 2.0](https://arxiv.org/abs/2411.07763): 632 real company data tasks. Shows where AI breaks.
2. [The Spider 2.0 code](https://github.com/xlang-ai/Spider2): 68 of the tasks run free on your laptop with DuckDB.
3. [AgentSM](https://arxiv.org/pdf/2601.15709): A 2026 idea: give the AI a memory of what it learned about your database.

## What to learn

Advanced SQL, Python, data modeling, dbt, Airflow or something like it, one cloud platform, testing data, and access control.

**How to stand out:** Publish one clean, tested pipeline that other people can run.

## Who to interview

Data engineers, analytics engineers, data platform managers, data security engineers.

Ask them:

- What breaks your pipeline most often?
- Would you let an AI agent touch production data? What would have to be true?

See [how to reach out](../outreach/linkedin.md).

## How to spot breakthroughs

The VLDB and SIGMOD conferences, the Databricks and Snowflake engineering blogs, the *Data Engineering Weekly* newsletter.

## A few ideas to get you thinking

Just examples. Use one, change it, or come up with your own.

| Type | Idea |
| --- | --- |
| Research | Does cleaning up table names and descriptions help AI write correct SQL? Measure before and after. |
| Project | An agent that finds and explains messy data, but has to ask before it changes anything. |
| Business | Get a small business out of 12 spreadsheets and into one clean database with a simple report. |

**Not sure where to start?** The research idea. The result is a number, companies care about it, and it uses SQL you already know.

## Other directions to explore

- Keeping personal data safe while still using it
- Live data: sports, traffic, sensors or markets as they happen
- Giving AI agents a good memory
- Tracking where a number came from, step by step
- Open data that helps a neighborhood or nonprofit

None of these fit? Even better. What do you do outside of class, and what would AI change about it?

## An easy first step

Run 3 of the free Spider tasks through an AI tool and write down exactly why each failure failed.

---

*Written December 2026 with AI help. People change jobs and startups move fast, so check anything before you quote it. [Back to the main page](../README.md)*

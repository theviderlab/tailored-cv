# Demo workspace: Alex Morgan

A complete, **fictional** workspace that shows what tailored-cv produces. Alex Morgan, Fieldstone Analytics, Larkspur Logistics and every other name, number and link here are made up.

It is a snapshot taken right after Alex tailored a CV to one posting: the profile already holds the answers Alex gave during that application.

## What's inside

| Path | What it shows |
|---|---|
| [`posting.md`](posting.md) | The job posting: Senior Python Engineer, Data Platform at Fieldstone Analytics. |
| [`profile/`](profile/) | The source of truth. Entries with `source: application fieldstone-analytics-…` were added from Alex's answers during this application (Kubernetes, SQS/SNS pipelines, Kafka as a gap, on-site days in Lisbon). |
| [`cv-base.md`](cv-base.md), [`cover-letter-base.md`](cover-letter-base.md) | The default CV and cover letter every application starts from. |
| [`output/fieldstone-analytics-senior-python-engineer/`](output/fieldstone-analytics-senior-python-engineer/) | The tailored CV and cover letter, as markdown and as the PDFs the build generates. |
| [`applications.md`](applications.md) | The application log. Only the Fieldstone output folder is included in this demo. |
| [`jobs/criteria.md`](jobs/criteria.md) | What Alex is looking for and the filter rules for job alerts (`job-inbox`). |
| [`eml/`](eml/) | Mails for the `job-inbox` demo: job alerts, recruiter messages, application updates, irrelevant mail and a suspicious one. [`eml/expected-inbox.md`](eml/expected-inbox.md) is the inbox a first run produces. |
| [`jobs/postings/`](jobs/postings/) | The text of four postings from those alerts. Their links are fictional and cannot be fetched, so these stand in for pasted texts. |
| [`jobs/extracted/`](jobs/extracted/) | The postings of each alert as the model should extract them. The `job-filter` tests use them. |

Compare `cv-base.md` with the tailored CV to see what the agent changed: the headline, the summary, the skills (Kubernetes and event-driven pipelines added) and the order and wording of the Larkspur bullets. Every new fact traces back to a profile entry.

## Try it

Build the demo PDFs yourself from `cv/`:

```sh
npm run cv -- ../examples/alex-morgan/output/fieldstone-analytics-senior-python-engineer/cv-fieldstone-analytics-senior-python-engineer.md
npm run cover -- ../examples/alex-morgan/output/fieldstone-analytics-senior-python-engineer/cover-letter-fieldstone-analytics-senior-python-engineer.md ../examples/alex-morgan/output/fieldstone-analytics-senior-python-engineer/cv-fieldstone-analytics-senior-python-engineer.md
```

Or explore the whole flow with your agent: copy this folder to `workspace/` (`cp -r examples/alex-morgan workspace`) and ask it to tailor Alex's CV to another posting. When you are ready to use your own data, replace it with `workspace.example/`.

### Try job-inbox

With the folder copied to `workspace/` and [uv](https://docs.astral.sh/uv/) installed, ask your agent to *"import the mails in workspace/eml"* (or run `/job-inbox` and choose to import `.eml` files when it asks about the mailbox). It sorts the 16 mails, filters and judges the postings, analyses the recruiter messages, applies the application updates to `workspace/applications.md` and writes `workspace/jobs/inbox.md`. Compare it with [`eml/expected-inbox.md`](eml/expected-inbox.md); [`eml/README.md`](eml/README.md) lists what should match. Then decide in plain words: *"apply to 15"* hands the posting over to `cv-tailor`, *"discard 13"*, *"decline Priya"*.

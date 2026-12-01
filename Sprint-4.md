**Dates:** November 16 to November 30, 2026
**Team:** Paul Fourment, Mohamad Alosta, Michael Derocher, Kimia Karimiyeganeh, Maher Waez

## What this sprint was about

Sprint 4 was our last sprint, so it was mostly about quality. We added unit tests for all our code, a full CI/CD pipeline and static analysis, reviewed each other's pull requests, and cleaned up the repo and wrote down our coding standards. The one big feature left was AI job matching, since we needed two AI features and only had one. We also picked a few stories of our own. We showed them to the TA during the labs, and he confirmed by email that they're fine.

## Required work

| Requirement | What covers it | Status |
| --- | --- | --- |
| Core features finished and tested | Built in Sprints 1 to 3. US-32 added tests wherever there weren't any | Done |
| At least two AI features | US-24 (resume review and autofill, Sprint 3) and US-31 (job matching) | Done |
| CI/CD pipeline | US-33. Every PR runs ESLint, the type check, the tests with coverage, CodeQL and a build, and `main` won't take a PR until they pass and a teammate approves it | Done |
| Static analysis | ESLint and CodeQL on every PR, with what they found and the fixes written up in the [static analysis doc](https://github.com/paulfusa/career-connect/blob/main/docs/static-analysis.md) | Done |
| Code review | Every PR we merged was approved by someone who didn't write it. How we review is in the [code review guide](https://github.com/paulfusa/career-connect/blob/main/docs/code-review.md) | Done |
| Repo organization and coding standards | Tests moved out of `src/` into `tests/`, and the [coding standards](https://github.com/paulfusa/career-connect/blob/main/docs/coding-standards.md) | Done |
| AI feature validation | A Validation section for both AI features in the [AI setup doc](https://github.com/paulfusa/career-connect/blob/main/docs/ai-setup.md) | Done |

## What we built

- **US-31: AI job matching** (Paul). Our second AI feature. The Job matches page suggests open jobs that fit your profile (or a resume you pick), says why, and lists the skills you're missing.
- **US-32: Unit test coverage** (Paul). Tests for the code that didn't have any. We ended the sprint with 518 tests and about 94% line coverage.
- **US-33: CI/CD pipeline** (Paul). Runs on every PR, and each merge to `main` builds and uploads the app.
- **US-06: Feature suggestions** (Mohamad). Job seekers and recruiters can suggest a feature and see what happened to it. Mohamad also added an admin role to review them, with a switch to see the site as a job seeker or a recruiter.
- **US-09: Company reviews** (Mohamad). Job seekers can rate a company out of 5 (half stars too) and write a review, and jobs show the company's stars. The story itself came from Maher's Sprint 1 user stories.
- **US-34: Recruiters with several companies** (Mohamad). A recruiter can have more than one company and only post jobs for their own, so reviews land on the right company. It came up while testing US-09.
- **US-29: Home dashboard** (Maher). A different dashboard for job seekers and recruiters, with their numbers, latest activity, what needs attention, and quick links.
- **US-35: Mobile UI** (Maher). The dashboard, the navigation, the job search and the notifications all work properly on phones, in both light and dark mode.
- **US-23: Searching job seekers** (Michael). Recruiters can search job seekers who are open to work by keyword, role and location.

We dropped US-18 (recruiter verification) so we wouldn't have to add more tables to the database we all share, and removed US-22 (messaging).

## Maintenance

- Maher fixed the dashboard still listing applicants from archived postings (#243), then cleaned up the UI and the phone layout, made it possible to delete a company with no jobs, added formatting to job descriptions, and fixed the company logos (#257).
- Kimia added All, Unread and Reminders filters to the notification inbox (#265).
- Mohamad fixed a bug that let users change their own role (#207).

## Quality and process

- Paul wrote the AI validation docs (#273) and made the CI checks required on `main` (#267).
- Kimia moved the last tests out of `src/`, wrote the coding standards (#271) and the code review guide with a PR template (#275), and took the minutes at both meetings.
- Mohamad wrote up the static analysis results (#268), and the plan, task breakdown, contribution log, README and summary report.
- Everyone wrote acceptance tests for their stories and an AI usage log.

## Links

- [Sprint 4 plan](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-4.md)
- [Sprint 4 contribution log](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-4-contributions.md)
- [Sprint 4 summary report (PDF)](https://github.com/paulfusa/career-connect/blob/main/docs/submissions/submission-4/SOEN341_CareerConnect_Sprint4_Summary_Report.pdf)
- Meeting minutes: [November 19](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-11-19-sprint-4-planning.md), [November 26](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-11-26-sprint-4-planning.md)
- [CI/CD pipeline](https://github.com/paulfusa/career-connect/blob/main/docs/ci-cd.md) and [unit tests](https://github.com/paulfusa/career-connect/blob/main/docs/testing.md)

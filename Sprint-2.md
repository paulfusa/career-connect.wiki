**Dates:** September 29 to October 26, 2026
**Team:** Paul Fourment, Mohamad Alosta, Michael Derocher, Kimia Karimiyeganeh, Maher Waez (Andrew Rowe dropped the course during the sprint)

## What this sprint was about

In Sprint 2 we built the features that everything else needed: resumes, job search and job details, and applying for jobs with status tracking. We also started on the recruiter side, wrote acceptance tests for every Sprint 1 and Sprint 2 story, and set up a CI pipeline that checks every pull request. At our October 1 and October 8 meetings we agreed to do the required features first, since the others build on them.

## Required features

| Feature | Stories | Status |
| --- | --- | --- |
| 1. User profile and resume management | US-04, US-10, US-11 | Done |
| 2. Job search and job listings | US-05, US-14 | Done |
| 3. Applying for jobs and tracking applications | US-15, US-20, and US-03 for the Offered and Rejected statuses | Done |
| 4. Recruiter dashboard and posting management | US-12, US-13, and viewing applications (US-15) and updating their status (US-20) | Started, finished in Sprint 3 |

## What we built

- **US-08: Email verification** and **US-17: Forgot password** (Maher). New accounts verify their email, and users can reset a forgotten password.
- **US-10 and US-11: Resumes** (Paul). Job seekers can upload, replace, delete and view their resumes.
- **US-12 and US-13: Job postings** (Michael). Recruiters can create, edit and delete job postings.
- **US-05 and US-14: Browsing and searching jobs** (Mohamad). A job list with Open, Closed and Draft badges, a details page, and search by keyword, company or location with filters for employment type and work mode.
- **US-15: Applying for a job** (Mohamad built the application table, Maher built the rest). Job seekers apply with one of their resumes and can withdraw before the deadline, and recruiters see who applied.
- **US-20: Application status tracking** (Kimia). Recruiters can mark an application Under Review or Interview, and job seekers see every status on My Applications.
- **US-07: Company profiles** (Maher), shown on each recruiter's postings.
- **US-03: Outcome messages** (Mohamad). Offers and rejections come with the recruiter's reasons and next steps, so applicants know where they stand.

## Other work

- Mohamad set up our first CI pipeline, which runs the type check and the tests on every pull request (#102).
- Everyone wrote at least two acceptance tests for each Sprint 1 and Sprint 2 story (#103).
- Mohamad took the minutes at the October 1, October 8 and October 22 meetings, and wrote the plan, task breakdown, contribution log and summary report.
- Some stories changed hands: US-05 and US-14 went from Michael to Mohamad, US-12 and US-13 from Andrew to Michael, and US-10 and US-11 from Kimia to Paul.
- Everyone wrote an AI usage log.

## Links

- [Sprint 2 plan](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-2.md)
- [Sprint 2 contribution log](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-2-contributions.md)
- [Sprint 2 summary report (PDF)](https://github.com/paulfusa/career-connect/blob/main/docs/submissions/submission-2/SOEN341_CareerConnect_Sprint2_Summary_Report.pdf)
- Meeting minutes: [October 1](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-10-01-sprint-2-planning.md), [October 8](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-10-08-sprint-2-planning.md), [October 22](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-10-22-sprint-2-planning.md)

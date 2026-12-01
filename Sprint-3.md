**Dates:** October 27 to November 16, 2026
**Team:** Paul Fourment, Mohamad Alosta, Michael Derocher, Kimia Karimiyeganeh, Maher Waez

## What this sprint was about

In Sprint 3 we finished the main features that were left: the recruiter dashboard, a history and stats page for job seekers, and notifications. We also started our generative AI feature, which was planned to take until Sprint 4 but ended up done this sprint. Every new story got unit tests that run in CI and two acceptance tests, like in Sprint 2.

## Required features

| Feature | Stories | Status |
| --- | --- | --- |
| 1. Recruiter dashboard and posting management | Most of it was done in Sprint 2 (US-12, US-13, US-15, US-20 and US-03). US-30 added archiving postings and filtering applications | Done |
| 2. Application analytics and history | US-25 | Done |
| 3. Notifications and reminders | US-26, plus US-27 for job offer emails | Done |
| 4. Generative AI feature | US-24 | Done |

## What we built

- **US-24: AI resume review and autofill** (Paul). The AI reviews a resume, against a job posting if you pick one, and can fill in your profile from it. Nothing gets saved until you choose what to keep.
- **US-25: Application history** (Michael). Job seekers get a page with a breakdown of their applications by status and a chart of the applications they sent over time.
- **US-26: Notifications and reminders** (Kimia). A bell with an unread count and an inbox. Recruiters hear about new applications, and job seekers about status changes, interviews, offers and rejections.
- **US-27: Job offer emails** (Maher). When a recruiter sends an offer, the applicant also gets an email with a link to see it on CareerConnect.
- **US-28: More job filters** (Mohamad). Minimum salary, date posted and open jobs only, sorting by the closest deadline or the highest salary, and company and city suggestions while typing.
- **US-19: Following** (Mohamad). Job seekers and recruiters can follow each other, and job seekers can show only the jobs of people they follow.
- **US-21: Dark mode** (Maher). Light, Dark or System, picked on the Settings page.
- **US-30: Archiving postings and filtering applications** (Michael). Recruiters can archive old postings and bring them back, and filter applicants by status or date. We added it on November 15 for what was still missing from feature 1, and Michael got it done the same day.

## Other work

- Everyone wrote unit tests for their stories, running in CI, and two acceptance tests per story.
- Paul set up the GitHub project board for the backlog and the sprint.
- Mohamad took the minutes at the November 5 and November 12 meetings, and wrote the plan, task breakdown, contribution log, README update and summary report.
- Everyone wrote an AI usage log.
- Maher's US-29 (a personalized home dashboard) was added near the end, then moved to Sprint 4.

## Links

- [Sprint 3 plan](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-3.md)
- [Sprint 3 contribution log](https://github.com/paulfusa/career-connect/blob/main/docs/sprints/sprint-3-contributions.md)
- [Sprint 3 summary report (PDF)](https://github.com/paulfusa/career-connect/blob/main/docs/submissions/submission-3/SOEN341_CareerConnect_Sprint3_Summary_Report.pdf)
- Meeting minutes: [November 5](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-11-05-sprint-3-planning.md), [November 12](https://github.com/paulfusa/career-connect/blob/main/docs/meeting-minutes/2026-11-12-sprint-3-planning.md)
- [AI setup](https://github.com/paulfusa/career-connect/blob/main/docs/ai-setup.md)

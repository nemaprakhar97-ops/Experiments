# Loopback

**Know who's worth your time before you invest it.**

[**Open Loopback**](https://loopback.nemaprakhar97.workers.dev) · [Project page](https://nemaprakhar97-ops.github.io/Experiments/)

Loopback is a free, non-commercial product I designed and built for job seekers in India. It helps candidates answer two questions they rarely get straight answers to: *will this company or recruiter actually reply?* and *would I want to work for this manager?*

> **About the source code.** Loopback's source code is kept private. This repository is a case study: it describes the problem, the product, the decisions behind it and how it is built, without publishing the code. The live app is open to try.

---

## The problem

For a hiring team, going silent costs nothing. For a candidate, it costs weeks. A recruiter promises an update "by Friday", Monday arrives, and the last message is buried in WhatsApp. Candidates sit through four or five rounds, take leave for interviews and turn down other processes, and then never hear back.

Three things make this worse:

- **The information is scattered.** Candidates track applications in spreadsheets, notes apps and inboxes. Few people know how many hours they have put into one company.
- **Every bad experience stays private.** When a company goes silent on ten candidates, each of those ten thinks it only happened to them.
- **Existing review sites answer the wrong question.** They mostly describe what it is like to work somewhere, written by employees. Candidates need to know how a company *hires*: whether it replies, keeps promises about timelines and gives feedback.

## Who it's for

- **Active job seekers**, especially in India, juggling several hiring processes at once across job portals, referrals and agencies.
- **People deciding whether to join a team**, who want to know how a specific reporting manager treats the people who report to them.

## What Loopback does

### 1. A private interview journal (useful on day one)

- Log every application with the company, role, source (LinkedIn, Naukri, referral, agency and so on) and the people involved.
- Track each interview round: type, date, panel and how it went.
- Record time invested, so you can see the hours a process has cost you.
- **Ghosting detection.** If a recruiter promised an update and the date has passed, or an interview has had no follow-up for two weeks, Loopback asks one question: *did they reply?* One tap records "replied", "still waiting" (checks back in three days) or "went silent".
- **Follow-up help.** It drafts a short, polite follow-up message you can copy and send yourself.
- **Personal analytics.** Which job portals actually lead to interviews and offers, and where your time goes.

Everything in the journal is private to you.

### 2. Company hiring scores (open to everyone)

Built from reviews candidates choose to share:

- **Silence rate:** how often candidates never heard back.
- **Decision rate:** how often a process reached a clear outcome.
- **On-time updates:** how often promised timelines were kept.
- **Feedback rate:** how often candidates received useful feedback.

A company only gets a score after at least three independent reviews.

### 3. Recruiter, interviewer and manager reviews (carefully)

Reviews work at three levels:

1. **Company**
2. **Recruiter or HR agency**
3. **Interviewer or reporting manager**

Named individuals are where reviews are most useful and most open to abuse. So a person's ratings stay **provisional and hidden** until **five independent accounts** have reviewed them. Below that threshold, their reviews still count towards the company score, but their name and details are not shown. This rule is enforced on the server before any data is sent, not just hidden in the page.

People who reported to a manager can review that manager too, with the same five-review threshold.

### 4. Give to get

Browsing company scores is free. Detailed reviews unlock after you make one genuine contribution, such as a review of a process you went through. This keeps the community useful without forcing anyone to share before they have got value from the journal.

## Key product decisions

- **Value before contribution.** A review site with no reviews is useless, so the journal had to be worth using on its own. Reviews are invited at the natural moment, when a process ends, rather than demanded at sign-up.
- **Silence is data.** "No reply" is a real outcome in the tracker, not a blank field. That one decision is what makes responsiveness measurable.
- **Not another employer review site.** Loopback is about the hiring process and the people running it, not office culture or salaries.
- **Thresholds over volume.** One angry review should not define a person. Named ratings need five independent reviewers, and company scores need three.
- **Careful about what counts as proof.** An email address, a burst of similar reviews or text similarity is not treated as proof that someone worked somewhere or is independent. Reviews go through moderation.
- **No data sales, no ads.** It is a community project, not a data business. Individual review data is never sold.
- **Free to run.** Everything runs on free tiers, so the project can stay free for users.

## Privacy approach

- **Private by default.** Notes, dates, timelines, time logs and contact details stay in your private journal. They never appear in a shared review.
- **Preview before sharing.** You see exactly what a review will show before it is submitted. Reviews are shown without the author's name.
- **Redaction on the server.** Names below the threshold are removed before data leaves the database, so they cannot be found by inspecting the page.
- **Own your data.** Anyone can permanently delete their account and everything they have written in one step from the privacy page.
- **Minimal sign-in data.** Sign-in is with Google. Loopback keeps only what it needs to identify your account.

Read the full [privacy policy](https://loopback.nemaprakhar97.workers.dev/privacy) and [terms](https://loopback.nemaprakhar97.workers.dev/terms).

## How it's built (high level)

- **Front end:** TypeScript and React, using the Next.js App Router model running on Vite.
- **Hosting:** a single Cloudflare Worker serves both the pages and the API, close to users, on the free tier.
- **Database:** Cloudflare D1 (SQLite). Schema changes are versioned migrations that are only ever added, never rewritten.
- **Sign-in:** Google sign-in implemented directly with OpenID Connect and PKCE, with protection against cross-site sign-in attacks. Sessions are random tokens that are stored only as hashes, so a database leak would not expose live sessions.
- **Access control:** every request is checked on the server for who owns the data. The browser is never trusted to say who the user is.
- **Testing:** an automated suite of nearly 400 checks runs against a throwaway database on every change. It covers access rules, privacy leaks, the review thresholds, spoofed identities and account deletion.
- **Delivery:** every change goes through a pull request with automated formatting, type and test checks. Production deploys are started by hand and record a database restore point first, so a bad release can be rolled back.

## How it evolved

Loopback started as a quick prototype built with an AI site builder. I then moved it to infrastructure I own and control, with its own sign-in, database and deployment pipeline. Along the way I reworked the review model to three levels with server-enforced thresholds, added ghosting detection and follow-up reminders to the journal, made "No reply" a real outcome, and added privacy and terms pages with one-step account deletion.

## What's next

- Optional email reminders for overdue follow-ups.
- An opt-in to let anonymised journal data improve company scores.
- Stronger credibility signals for reviewers, beyond counting distinct accounts.

## Feedback

Try it at [loopback.nemaprakhar97.workers.dev](https://loopback.nemaprakhar97.workers.dev) and use the **Feedback** button inside the app. Please keep names and private interview details out of public GitHub issues.

---

Designed and built by Prakhar Nema.

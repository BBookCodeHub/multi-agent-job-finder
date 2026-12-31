# Multi-Agent Job Finder System

A multi-agent system that finds newly opened jobs, vets them against a resume, tailors an honest resume for the strong matches, and logs everything in a tracker for review. Four dedicated AI agents do the judgment work, Python scripts enforce the rules, and a human makes the final call.

It's a personal project in multi-agent design: each agent has one clear job, the agents check each other's work, and real guardrails limit what they can do.

**Created:** *December 2026*

**Built with:** Claude Code (custom agents + skills) · Python · Excel

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=fff)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Multi-Agent](https://img.shields.io/badge/AI-Multi--Agent_System-6E40C9)
![Human in the Loop](https://img.shields.io/badge/Human-In_the_Loop-success)
![Data Leak Prevention](https://img.shields.io/badge/Security-Data_Leak_Prevention-red)

---

## What it does

One command runs the whole pipeline:

1. **Find:** searches company job boards and the wider web for roles opened in the past week.
2. **Filter:** scripts drop duplicates and anything that misses the search criteria, and log the reason.
3. **Assess:** scores each remaining job against the resume, with evidence for every strength and gap.
4. **Tailor:** writes one resume per strong match, using only facts from a master resume.
5. **Review:** a separate agent rescores the finished resume and checks every claim.
6. **Deliver:** updates an Excel tracker, builds a weekly report, and sends a desktop alert for top matches.

The system never submits an application. It does the legwork, then a human reviews the matches, edits the resumes as needed, and decides what to submit.

## Why I built it

I wanted to work on a real-world problem. People are having trouble landing jobs today, and on LinkedIn I kept seeing people say they never make it past the application stage. That inspired the idea, and it left me with two questions: what does it take to stand out in today's job market, and how can someone approach such a daunting task efficiently?

This project is my attempt at an answer: let agents handle the repetitive searching and sorting, so a person can spend their time on the roles that truly fit and on telling their story honestly.

I also built it to learn by doing. I wanted real, hands-on experience designing a team of agents instead of a single prompt: where to let them work on their own, where to put hard rules around them, and where a human needs to stay in the loop.

## How it flows

![How the Multi-Agent Job Finder System works](screenshots/how-it-works.png)

Four agents work in sequence, the Manager sends back anything that needs fixing, and a human has the last word. For the full picture, see [A closer look at the system](#a-closer-look-at-the-system).

## Meet the agents

| Agent | Role | What it does | Guardrail |
|-------|------|--------------|-----------|
| **1. Job Finder** | Researcher | Checks 130+ company boards across Greenhouse, Lever, and Ashby, plus web search that surfaces listings from LinkedIn, Glassdoor, Indeed, and others | Only roles opened in the past week move forward |
| **2. Job Assessor** | Analyst | Weighs fit, strengths, gaps, and company health, then suggests resume improvements | Must quote the resume as evidence |
| **3. Resume Prepper** | Writer | Produces one tailored `.docx` resume per job | Every line must cite the master resume |
| **4. Manager** | Quality reviewer | Rescores the finished resume and checks each claim before a human sees it | Scores the resume before seeing the Assessor's credits |

**How they check each other:** the Manager can send a resume back to the Prepper, or an assessment back to the Assessor, for up to two rounds of fixes. If the problems remain, the job is held with a reason instead of being passed along.

## Data leak prevention

I added this protection because these agents work with my personal information and can take many steps without me watching each one. I didn't want to find out about a leak after the fact, so I built safeguards into the system itself. When a system can act on its own, I'd rather be safe than sorry.

Telling an agent to "keep this private" is only an instruction. These controls check what it actually tries to do:

| Control | What it does |
|---------|--------------|
| **Check before sending** | Inspects every shell command, web search, and page fetch before it runs |
| **Personal data detection** | Blocks web requests that contain contact details, a full name, or passages from the resume |
| **File protection** | Blocks file uploads, and commands that combine internet access with private files |
| **Script inspection** | Looks inside the scripts a command runs, so a request can't simply be tucked into a file |
| **Fewer ways out** | Email, file-sharing, and publishing tools are turned off for the project |
| **Fail closed** | If the check itself fails, the request is blocked instead of allowed |

When something is blocked, the agent is told what type of data was found, never the data itself. Automated tests cover both sides: common leak attempts are stopped, and normal job searching still works.

**Known limits:** this is a safety net, not a full DLP product. It is built to catch mistakes and straightforward leaks, not code deliberately written to disguise what it sends. It also controls what the agents send to the web, not what the AI model reads, since the model needs the resume to do its job.

## How it's built

**Agents judge, scripts enforce.** Anything with one right answer (dates, pay limits, duplicates, score arithmetic, Excel updates) is handled by a Python script. Agents are only used where judgment is needed.

**Honest by design.** The master resume is the only source of facts. Scripts reject unsupported numbers and names, and copy job titles, dates, and employers over directly so they can't be reworded.

**Gaps become questions.** When a posting asks for something the resume doesn't show, the Assessor writes a question instead of filling in the blank. If there is a real example, it gets added to the master resume and the affected resumes can be rebuilt and rescored.

### A closer look at the system

For anyone who wants the details, this is the full architecture, including the scripts between the agents and the feedback loop that turns resume gaps into questions.

![Multi-Agent Job Finder System detailed architecture](screenshots/architectural-diagram.png)

A single orchestrating session starts every agent and script in order. Agents never start each other. They hand work over through files, so each step can be inspected afterward.

## What the output looks like

Each run ends in an Excel tracker. The weekly tab ranks the matches and shows each one's estimated score, main gaps, and the questions that could raise it, with links to the posting and the tailored resume.

![Job tracker layout with sample data](screenshots/tracker-sample.png)

*Illustration of the tracker's layout. The companies, scores, and details are sample data.*

## Early performance

The December 27 run alone screened 15,474 postings across 133 company boards. Each run checks every listed posting by title and date opened, and saves only new ones that are recent and match the target roles.

This is what happened to the jobs saved across the initial runs, December 22 to 27, 2026:

| Stage | Jobs |
|-------|------|
| Saved from job boards and web search | 234 |
| Passed the filters and assessed | 72 |
| Worth a tailored resume | 8 |
| Cleared final review and reached the tracker | 7 |

The scripts behind it are covered by 256 automated tests, all passing as of December 28, 2026.

## Testing the Manager

An honesty check is only useful if it catches dishonest work. On December 30, 2026, I ran a test with false claims planted in copies of the tailored resumes. They were subtle changes, such as "coordinated" becoming "led".

| Test | Result |
|------|--------|
| 8 subtle false claims across 4 resumes | Manager caught all 8 |
| 1 honest resume, as a control | Passed with no false alarms |
| 3 cruder false claims, such as a changed number | Blocked by the scripts before a resume was built |

**Limits of this test:** it's a small sample with a single honest resume. It also wasn't fully blind, because the project's shared instructions mention this kind of test. Claude wrote the false claims and also powers the Manager, so claims written by a person could be harder to catch. That's one reason a human still reviews every resume.

## A few things I figured out along the way

- **There is no universal ATS score.** Employers' systems don't share a standard, so mine is labeled an *estimated match*: how much of a posting the resume honestly covers.
- **Better wording only goes so far.** Rewording raised the estimate for only 3 of the 72 jobs assessed. Missing facts mattered far more, which is why the question loop exists.
- **A score is only good for the version it reviewed.** Early on, a rebuilt resume kept its old score, so unreviewed work could look approved. Now any reworded resume is flagged and goes back to the Manager.

## Next up (not built yet)

- **Email alerts** alongside the desktop notifications.
- **Broader coverage** of employers that use other hiring platforms.

## Skills demonstrated

Multi-agent orchestration, agent role design, human-in-the-loop workflow, AI guardrails, data leak prevention (DLP), secure-by-default design, Python automation, automated testing.

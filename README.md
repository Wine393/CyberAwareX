# 🛡️ CyberAwareX

**Developing a Cyber Scam Awareness Website for University Students**

**Academic project** · 1501115 Computer Engineering Essentials · Mae Fah Luang University

> This repository contains the project report and survey results. The website's source code is not included.

## Overview

University students in Thailand are frequent targets of online scams such as fake part-time jobs, scholarship and tuition scams, and phishing links. This project designs a bilingual (Thai-English) web platform that teaches students to recognise and avoid them.

## Objectives

- Measure students' current awareness of cyber scams
- Provide interactive tutorials, real-life examples, infographics and quizzes
- Evaluate learning gains with a pre-test and post-test
- Encourage long-term safe online behaviour
- Support Thailand's National Cybersecurity Strategy (2021–2027)

## Website design

The learning path is **Pre-Test → Learn → Quiz → Post-Test**, followed by a results dashboard.

| Component | Description |
|---|---|
| Pre-test | 5 multiple-choice questions |
| Learning content | 6 topics: phishing, social engineering, financial fraud, malware, identity theft, protection tips |
| Scenario quiz | 8 realistic scam situations with immediate feedback |
| Post-test | 15 questions |
| Results dashboard | Score comparison and personalised feedback |

**Technology described in the report:** React, TypeScript, Tailwind CSS, React Router, Context API and Vite, using mock data with a backend-ready service layer.

## Pre-test survey (120 students)

Most respondents were from Mae Fah Luang University, and about 75% were first-year students. The average awareness score was **7.6 / 10**.

- About 60% correctly identified phishing emails
- Only 35% recognised social engineering such as impersonation or fraudulent calls
- About 70% reported using weak or repeated passwords

![Distribution of pre-test scores](survey-scores.png)

<details>
<summary>Respondent profile</summary>

![Respondents by school](survey-faculty.png)
![Respondents by year of study](survey-year.png)

</details>

## Scope and limitations

- An academic prototype for awareness and education, not a scam detection tool
- A sample of about 100–120 students may not represent all university students
- Results depend on participants answering honestly
- Post-test results are not part of this report

## Full report

[Project report (PDF)](project-report.pdf)

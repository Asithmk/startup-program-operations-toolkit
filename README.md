# Startup Program Operations Toolkit

> Portfolio project: a fictional startup accelerator operations toolkit based in Heilbronn, Germany. **All sample data is fictional demonstration data.**

## Project Overview

This project demonstrates practical programme support and business operations skills through an Excel-based operating workbook and a short management presentation.

It models the day-to-day coordination of startup applications, programme events, participant registrations, attendance and follow-ups.

## Business Problem

Startup programmes coordinate many parallel workflows: applicant communication and evaluation, event logistics, participant lists, attendance capture and post-event follow-up.

When records are scattered across files or updated inconsistently, programme teams can lose visibility of pipeline progress, event readiness and actions requiring attention.

## Project Objectives

- Provide a structured, filterable startup application CRM.
- Plan programme workshops and events with clear ownership and readiness status.
- Track event registrations, attendance and participant follow-ups.
- Surface a concise management view using formula-driven KPIs and charts.
- Communicate operational observations and recommended actions in a management report.

## Features

- Five-sheet Excel workbook with a management dashboard, startup CRM, events planner, participant register and user guide.
- Excel tables, filters, frozen headers, dropdown validation and conditional formatting.
- Formula-driven dashboard KPIs for applications, pipeline stages, accepted and interview-stage startups, events, registrations, attendance and follow-ups.
- Application pipeline and event registration charts.
- Five-slide PowerPoint management report using the same sample dataset.
- Fictional sample records with `example.com` email addresses.

## Tools Used

- **Microsoft Excel:** Workbook structure, formulas, charts, dropdowns and conditional formatting.
- **Python and openpyxl:** Excel workbook generation.
- **Python and python-pptx:** PowerPoint presentation generation.
- **Markdown:** Project documentation.
- **GitHub:** Project version control and portfolio presentation.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| Dashboard | KPI cards, application-stage and event-participation charts, management insights |
| Startup CRM | Applicant records, stage, evaluation score, next action and programme manager |
| Events Planner | Event calendar, category, capacity, organiser and preparation status |
| Participants | Registrations, attendance status and follow-up tracking |
| Read Me | Definitions, update guidance, dropdown usage and limitations |

## Dashboard Highlights

The included fictional snapshot contains:

| KPI | Result |
|---|---:|
| Startup applications | 24 |
| Accepted startups | 8 |
| Applications in interview | 5 |
| Programme events | 12 |
| Participant registration records | 59 |
| Attendance rate | 90% |
| Outstanding follow-ups | 6 |

The attendance rate is calculated as attended participants divided by attended plus no-show records for completed events. Future sessions marked `Not yet held` are excluded.

The dashboard calculates values from the source worksheets rather than hardcoding KPI results.

## Screenshots

The following screenshots provide a visual overview of the workbook and management presentation.

### 1. Management Dashboard

![Dashboard overview](dashboard.png)

### 2. Startup CRM

![Startup CRM](startup-crm.png)

### 3. Events Planner

![Events Planner](events-planner.png)

### 4. Participant Tracking

![Participant tracking](participants.png)

### 5. Management Report

![Management report](management-report.png)

## How to Use the Workbook

1. Open `Startup_Program_Operations_Toolkit.xlsx` in Microsoft Excel or a compatible spreadsheet application.
2. Start on **Dashboard** for the management snapshot.
3. Add or update applicants in **Startup CRM**. Use the stage dropdown and enter an evaluation score from 1 to 5.
4. Maintain event details and preparation status in **Events Planner**.
5. Add one row per participant-event registration in **Participants**. Use the dropdowns to record registration, attendance and follow-up status.
6. Review the dashboard after updating source records. Excel is configured to recalculate formulas on open.
7. Read the **Read Me** worksheet for KPI definitions and operating notes.

## Project Files

| File | Description |
|---|---|
| `Startup_Program_Operations_Toolkit.xlsx` | Main Excel operations workbook |
| `Management_Report.pptx` | Five-slide management report |
| `README.md` | Project documentation and screenshots |
| `dashboard.png` | Dashboard screenshot |
| `startup-crm.png` | Startup CRM screenshot |
| `events-planner.png` | Events planner screenshot |
| `participants.png` | Participant tracking screenshot |
| `management-report.png` | PowerPoint screenshot |

## Limitations

- All companies, founders, contact details, participants and events are fictional. Email addresses use the reserved `example.com` domain and are not contact details.
- This is a standalone portfolio demonstration. No live CRM, calendar, email, registration, attendance or analytics integrations are implemented.
- Attendance is recorded manually; the attendance rate is a simple operational metric, not a measure of programme outcomes.
- The sample dashboard formula and chart ranges are prepared for the included record capacity. If the dataset is expanded substantially, extend the corresponding formula and chart ranges.
- The workbook is not a production database and should not be used to store sensitive personal information.

## Future Improvements

- Add a structured action log with owners, due dates, priorities and overdue flags.
- Add cohort-level views and conversion metrics by application source or sector.
- Introduce capacity utilisation and waitlist monitoring per event.
- Add an event feedback score and post-event evaluation workflow.
- If deployed in a real organisation, assess appropriate access controls, retention rules and GDPR-compliant data handling before connecting operational systems.

## Skills Demonstrated

- Programme coordination and operational planning.
- Startup application pipeline management.
- Event planning and participant management.
- Excel reporting, formulas and dashboard development.
- Data organisation and quality control.
- Management reporting and stakeholder communication.
- Documentation and version control using GitHub.

---

**Portfolio Note:** This fictional project is designed to demonstrate programme coordination, structured data management, Excel reporting and stakeholder-oriented communication. It does not represent actual Campus Founders data or internal processes.

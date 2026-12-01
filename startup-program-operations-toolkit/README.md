# Startup Program Operations Toolkit

> Portfolio project: a fictional startup accelerator operations toolkit
> based in Heilbronn, Germany. **All sample data is fictional
> demonstration data.**

## Project overview

This project demonstrates practical programme support and business
operations skills through an Excel-based operating workbook and a short
management presentation. It models the day-to-day coordination of
startup applications, programme events, participant registrations,
attendance and follow-ups.

## Business problem

Startup programmes coordinate many parallel workflows: applicant
communication and evaluation, event logistics, participant lists,
attendance capture and post-event follow-up. When records are scattered
across files or updated inconsistently, programme teams can lose
visibility of pipeline progress, event readiness and actions requiring
attention.

## Project objectives

-   Provide a structured, filterable startup application CRM.
-   Plan programme workshops and events with clear ownership and
    readiness status.
-   Track event registrations, attendance and participant follow-ups.
-   Surface a concise management view using formula-driven KPIs and
    charts.
-   Communicate operational observations and recommended actions in a
    management report.

## Features

-   Five-sheet Excel workbook with a management dashboard, startup CRM,
    events planner, participant register and user guide.
-   Excel tables, filters, frozen headers, dropdown validation and
    conditional formatting.
-   Formula-driven dashboard KPIs for applications, pipeline stages,
    accepted and interview-stage startups, events, registrations,
    attendance and follow-ups.
-   Application pipeline and event registration charts.
-   Five-slide PowerPoint management report using the same sample
    dataset.
-   Fictional sample records with `example.com` email addresses.

## Tools used

-   Microsoft Excel-compatible workbook structure (created with Python
    and `openpyxl`)
-   PowerPoint presentation (created with Python and `python-pptx`)
-   Markdown documentation
-   Python for repeatable file generation and validation

## Workbook structure

  ---------------------------------------------------------------------
  Worksheet                          Purpose
  ---------------------------------- ----------------------------------
  Dashboard                          KPI cards, application-stage and
                                     event-participation charts,
                                     management insights

  Startup CRM                        Applicant records, stage,
                                     evaluation score, next action and
                                     programme manager

  Events Planner                     Event calendar, category,
                                     capacity, organiser and
                                     preparation status

  Participants                       Registrations, attendance status
                                     and follow-up tracking

  Read Me                            Definitions, update guidance,
                                     dropdown usage and limitations
  ---------------------------------------------------------------------

## Dashboard highlights

The included fictional snapshot contains:

-   **24** startup applications
-   **8** accepted startups
-   **5** applications in interview
-   **12** programme events in the calendar
-   **59** participant registration records
-   **Attendance rate:** 90% (attended ÷ attended + no-show, completed
    events only)
-   **Outstanding follow-ups:** 6 participant rows flagged `Yes`

The workbook dashboard calculates values from the source worksheets
rather than hardcoding KPI results. The attendance-rate denominator
excludes future sessions marked `Not yet held`.

## How to use the workbook

1.  Open `Startup_Program_Operations_Toolkit.xlsx` in Excel or a
    compatible spreadsheet application.
2.  Start on **Dashboard** for the management snapshot.
3.  Add or update applicants in **Startup CRM**. Use the stage dropdown
    and enter an evaluation score from 1 to 5.
4.  Maintain event details and preparation status in **Events Planner**.
5.  Add one row per participant-event registration in **Participants**.
    Use the dropdowns to record registration, attendance and follow-up
    status.
6.  Review the dashboard after updating source records. Excel is
    configured to recalculate formulas on open.
7.  Read the **Read Me** worksheet for KPI definitions and operating
    notes.

## Screenshots

Add screenshots before publishing the repository:

-   `![Dashboard overview](screenshots/dashboard.png)`
-   `![Startup CRM](screenshots/startup-crm.png)`
-   `![Events Planner](screenshots/events-planner.png)`
-   `![Participant tracking](screenshots/participants.png)`
-   `![Management report](screenshots/management-report.png)`

Create a `screenshots/` directory and replace these placeholders with
your own workbook and presentation screenshots.

## Limitations

-   All companies, founders, contact details, participants and events
    are fictional. Email addresses use the reserved `example.com` domain
    and are not contact details.
-   This is a standalone portfolio demonstration. No live CRM, calendar,
    email, registration, attendance or analytics integrations are
    implemented.
-   Attendance is recorded manually; the attendance rate is a simple
    operational metric, not a measure of programme outcomes.
-   The sample dashboard formula and chart ranges are prepared for the
    included record capacity. If the dataset is expanded substantially,
    extend the corresponding formula and chart ranges.
-   The workbook is not a production database and should not be used to
    store sensitive personal information.

## Future improvements

-   Add a structured action log with owners, due dates, priorities and
    overdue flags.
-   Add cohort-level views and conversion metrics by application source
    or sector.
-   Introduce capacity utilisation and waitlist monitoring per event.
-   Add an event feedback score and post-event evaluation workflow.
-   If deployed in a real organisation, assess appropriate access
    controls, retention rules and GDPR-compliant data handling before
    connecting operational systems.

------------------------------------------------------------------------

**Portfolio note:** This fictional project is designed to demonstrate
programme coordination, structured data management, Excel reporting and
stakeholder-oriented communication. It does not represent actual Campus
Founders data or internal processes.

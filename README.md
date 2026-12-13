I build data and automation tools for accounting and finance teams: dashboards, data pipelines and accounting-system integrations, on Azure, Python, JavaScript and C#.

## Featured

### [InnVa](https://github.com/trisglenanne9/innva)

A data entry web app for an accounting firm in Malaysia. It reads the paperwork the firm's clients send in, a person checks each document, and the app enters it into that client's accounting software, AutoCount. It is built as a hosted web app, with a small service beside AutoCount that only ever calls out. In use since September 2026.

[![Cover: A month of clients' paperwork, entered for you and checked by people. Click to watch the 1:29 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/innva/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/innva/video.mp4)

**[Click through the app](https://trisglenanne9.github.io/innva/)** (made-up data) · [Architecture](https://github.com/trisglenanne9/innva/blob/main/docs/ARCHITECTURE.md) · [Operations guide](https://github.com/trisglenanne9/innva/blob/main/docs/GUIDE.md)

### [Audit Workflow Case Study](https://github.com/trisglenanne9/audit-workflow-case-study)

I was asked to document an audit department's whole workflow, because management could not see how a job moved from start to finish or why so many ran late. I interviewed every role, mapped the work across three business units, and checked 118 problems raised by staff against a full year of the department's own job records. The finding: most of a job's time is spent waiting, on the client or between teams, not doing audit work. The result was a clickable process map and a proposal for the first phase of automation.

[![Watch the 1:10 walkthrough](https://raw.githubusercontent.com/trisglenanne9/audit-workflow-case-study/main/docs/images/video-cover.png)](https://audit-workflow-case-study.pages.dev/media/walkthrough.mp4)

**[Read the case study](https://audit-workflow-case-study.pages.dev/)** · [Try the demo explorer](https://audit-workflow-case-study.pages.dev/demo/) (invented firm) · [User guide](https://github.com/trisglenanne9/audit-workflow-case-study/blob/main/docs/GUIDE.md)

### [Billing & Collection Dashboard](https://github.com/trisglenanne9/billing-collection-dashboard)

A hosted, shared dashboard for an accounting firm's leadership, built entirely on the Microsoft 365 and Azure the firm already has, so no one's computer has to be switched on to run it. Finance's 30 or so spreadsheets stay on SharePoint and are only ever read; the old Power BI report's logic and metrics were rebuilt one for one, with the few mistakes found fixed. The figures and comments sit in one private store that everyone shares, and only people with a company login can open it. Comments become action items with automatic email reminders. No new licences, close to zero running cost.

[![Cover: How a long report became a shared, hosted dashboard. Click to watch the 1:29 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/billing-collection-dashboard/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/billing-collection-dashboard/video.mp4)

**[Try the demo](https://trisglenanne9.github.io/billing-collection-dashboard/)** (made-up data) · [How it works](https://github.com/trisglenanne9/billing-collection-dashboard#how-it-works) · [User guide](https://github.com/trisglenanne9/billing-collection-dashboard/blob/main/docs/GUIDE.md)


### [Job Performance Dashboard](https://github.com/trisglenanne9/job-performance-dashboard)

On time, on budget and on point for an accounting firm's audit and tax jobs. It replaced a Power BI report: 29 sources the teams already keep are read, never changed, and one Python engine on Azure Functions rebuilds every figure on Refresh. Click any slice or team and every chart follows, down to the client; a warning appears when a source file fails or moves. Job statuses matched the old report 100% before go-live.

**[Try the demo](https://trisglenanne9.github.io/job-performance-dashboard/)** (made-up data) · [How it's built](https://github.com/trisglenanne9/job-performance-dashboard/blob/main/docs/ARCHITECTURE.md) · [User guide](https://github.com/trisglenanne9/job-performance-dashboard/blob/main/docs/GUIDE.md)

[![Clicking a slice filters every chart, then a team opens to its clients](https://raw.githubusercontent.com/trisglenanne9/job-performance-dashboard/main/docs/images/demo.gif)](https://github.com/trisglenanne9/job-performance-dashboard)

### [AutoCount Bridge](https://github.com/trisglenanne9/autocount-bridge)

An outbound-only C# bridge that turns the AutoCount Accounting 2.2 desktop SDK into a safe job worker for a web app.

## Tools

Python · pandas · Azure Functions · Azure Static Web Apps · Azure Blob and Table Storage · Microsoft Graph · JavaScript · Chart.js · C# · GitLab CI

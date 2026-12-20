I build data and automation tools for accounting and finance teams: dashboards, data pipelines and accounting-system integrations, on Azure, Python, JavaScript and C#.

## Featured

### [InnVa](https://github.com/trisglenanne9/innva)

A data entry web app for an accounting firm in Malaysia. It reads the paperwork the firm's clients send in, a person checks each document, and the app enters it into that client's accounting software, AutoCount. It is built as a hosted web app, with a small service beside AutoCount that only ever calls out. In use since September 2026.

[![Cover: A month of clients' paperwork, entered for you and checked by people. Click to watch the 1:29 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/innva/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/innva/video.mp4)

**[Click through the app](https://trisglenanne9.github.io/innva/)** (made-up data) · [Architecture](https://github.com/trisglenanne9/innva/blob/main/docs/ARCHITECTURE.md) · [Operations guide](https://github.com/trisglenanne9/innva/blob/main/docs/GUIDE.md)

### [Audit Workflow Case Study](https://github.com/trisglenanne9/audit-workflow-case-study)

I was asked to document an audit department's whole workflow, because management could not see how a job moved from start to finish or why so many ran late. I interviewed every role, mapped the work across three business units, and checked each problem staff raised against a full year of the department's own job records. The finding: most late jobs lost their time outside the audit work itself, before the job started or in review. The result was a clickable process map and a proposal for the first phase of automation.

[![Cover: Mapping an audit practice, end to end. Click to watch the 1:15 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/audit-workflow-case-study/main/docs/images/video-cover.png)](https://audit-workflow-case-study.pages.dev/media/walkthrough.mp4)

**[Read the case study](https://audit-workflow-case-study.pages.dev/)** · [Try the demo explorer](https://audit-workflow-case-study.pages.dev/demo/) (invented firm) · [User guide](https://github.com/trisglenanne9/audit-workflow-case-study/blob/main/docs/GUIDE.md)

### [Billing & Collection Dashboard](https://github.com/trisglenanne9/billing-collection-dashboard)

A hosted, shared dashboard for an accounting firm's leadership, built entirely on the Microsoft 365 and Azure the firm already has, so no one's computer has to be switched on to run it. Finance's 30 or so spreadsheets stay on SharePoint and are only ever read; the old Power BI report's logic and metrics were rebuilt one for one, with the few mistakes found fixed. The figures and comments sit in one private store that everyone shares, and only people with a company login can open it. Comments become action items with automatic email reminders. No new licences, close to zero running cost.

[![Cover: How a long report became a shared, hosted dashboard. Click to watch the 1:29 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/billing-collection-dashboard/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/billing-collection-dashboard/video.mp4)

**[Try the demo](https://trisglenanne9.github.io/billing-collection-dashboard/)** (made-up data) · [How it works](https://github.com/trisglenanne9/billing-collection-dashboard#how-it-works) · [User guide](https://github.com/trisglenanne9/billing-collection-dashboard/blob/main/docs/GUIDE.md)


### [Job Performance Dashboard](https://github.com/trisglenanne9/job-performance-dashboard)

A hosted, shared dashboard that shows whether an accounting firm's audit and tax jobs are on time, on budget and checked for quality. It replaced a Power BI report that needed a licence for every viewer. About 30 files the teams already keep stay where they are and are only ever read; one Python engine on Azure rebuilds every figure when someone presses Refresh, using the old report's rules, written once in code. Only people with a company sign-in can open it, and the page names any source file that fails or moves. In use since June 2026.

[![Cover: Is every job on time, within budget and checked for quality? Click to watch the 1:29 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/job-performance-dashboard/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/job-performance-dashboard/video.mp4)

**[Try the demo](https://trisglenanne9.github.io/job-performance-dashboard/)** (made-up data) · [How it's built](https://github.com/trisglenanne9/job-performance-dashboard/blob/main/docs/ARCHITECTURE.md) · [User guide](https://github.com/trisglenanne9/job-performance-dashboard/blob/main/docs/GUIDE.md)

### [SME Quote Dashboard](https://github.com/trisglenanne9/sme-quote-dashboard)

A hosted dashboard for an advisory group's sales and finance teams: quotes, accepted work, invoices and payments across its five companies. It replaced a shared Excel workbook that only one person could refresh, by hand. The team's files stay on SharePoint and are only ever read, and the workbook's 16 steps were rewritten in Python one by one, so its logic carries over. Now anyone with a company login can press Refresh, and everyone sees the same figures.

[![Cover: Same Excel files. No manual refresh. Click to watch the 1:25 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/sme-quote-dashboard/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/sme-quote-dashboard/video.mp4)

**[Try the demo](https://trisglenanne9.github.io/sme-quote-dashboard/)** (made-up data) · [How it works](https://github.com/trisglenanne9/sme-quote-dashboard#how-it-works) · [User guide](https://github.com/trisglenanne9/sme-quote-dashboard/blob/main/docs/GUIDE.md)

### [SME Quote Web App](https://github.com/trisglenanne9/sme-quote-webapp)

A secure Azure web app that replaced a business development team's Power BI report. Only the report's builder could refresh it, so everyone else had to ask and wait. Now any member of staff can press Refresh and have new figures in about a minute, and only company accounts can sign in. Every number is rebuilt from the old report's rules, and each card shows its formula on the page. In use since May 2026.

[![Cover: A Power BI report rebuilt as a secure Azure web app. Click to watch the 1:28 walkthrough.](https://raw.githubusercontent.com/trisglenanne9/sme-quote-webapp/main/docs/images/video-cover.png)](https://trisglenanne9.github.io/sme-quote-webapp/video.mp4)

**[Try the demo](https://trisglenanne9.github.io/sme-quote-webapp/)** (made-up data) · [How it works](https://github.com/trisglenanne9/sme-quote-webapp#how-it-works) · [User guide](https://github.com/trisglenanne9/sme-quote-webapp/blob/main/docs/GUIDE.md)

### [AutoCount Bridge](https://github.com/trisglenanne9/autocount-bridge)

The small C# service behind InnVa that enters documents into AutoCount. AutoCount Accounting 2.2 is desktop software with no web API, so the bridge runs beside it as a safe job worker and only ever calls out to the web app: nothing from the internet can reach the accounting server.

## Tools

Python · pandas · Node.js · Azure Functions · Azure Static Web Apps · Azure Blob and Table Storage · Microsoft Graph · Microsoft Entra ID · JavaScript · Chart.js · SQLite · C# · GitLab CI

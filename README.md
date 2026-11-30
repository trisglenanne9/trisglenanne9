I build data and automation tools for accounting and finance teams: dashboards, data pipelines and accounting-system integrations, on Azure, Python, JavaScript and C#.

## Featured

### [InnVa](https://github.com/trisglenanne9/innva)

Supplier invoices, receipts and expense claims for an accounting firm in Malaysia, read by AI, checked by people and posted into AutoCount Accounting 2.2, for many client companies from one screen. The app matches the supplier, suggests the account for every line, and stops the quiet mistakes, such as an invoice keyed twice, before they reach the books. In production since September 2026, posting into five client books.

https://github.com/user-attachments/assets/2de3ddaa-054b-499a-b9d8-c6c958d2e6c7

**[Click through the app](https://trisglenanne9.github.io/innva/)** (made-up data) · [Architecture](https://github.com/trisglenanne9/innva/blob/main/docs/ARCHITECTURE.md) · [Operations guide](https://github.com/trisglenanne9/innva/blob/main/docs/GUIDE.md)

### [Audit Workflow Case Study](https://github.com/trisglenanne9/audit-workflow-case-study)

An audit department knew its jobs ran late, but nobody could say why. I interviewed every role, mapped the whole job across three business units, and tested 118 pain points against about 2,500 job records. The finding: fieldwork takes a median of 6 days, while the whole job takes 80. The result was a clickable process map and a Phase 1 proposal for automation.

[![Watch the 1:30 walkthrough](https://raw.githubusercontent.com/trisglenanne9/audit-workflow-case-study/main/docs/images/video-cover.png)](https://audit-workflow-case-study.pages.dev/media/walkthrough.mp4)

https://github.com/user-attachments/assets/6faeedaf-4dda-412a-98d5-36445c40257f

**[Read the case study](https://audit-workflow-case-study.pages.dev/)** · [Try the demo explorer](https://audit-workflow-case-study.pages.dev/demo/) (invented firm) · [User guide](https://github.com/trisglenanne9/audit-workflow-case-study/blob/main/docs/GUIDE.md)

### [CoE Dashboard](https://github.com/trisglenanne9/coe-dashboard)

Billing and collection for an accounting firm's leadership, built entirely on the Microsoft 365 and Azure the firm already has. Finance's 30 or so spreadsheets stay on SharePoint and are only ever read. The figures and comments sit in a locked store in the firm's own Azure, and leaders open the dashboard with their company login. Comments become action items with automatic email reminders. No new licences, close to zero running cost, and 150 of 150 figures matched the old Power BI report at go-live.

**[Try the demo](https://trisglenanne9.github.io/coe-dashboard/)** (made-up data) · [How it works](https://github.com/trisglenanne9/coe-dashboard#how-it-works) · [User guide](https://github.com/trisglenanne9/coe-dashboard/blob/main/docs/GUIDE.md)

[![How the CoE Dashboard is built](https://raw.githubusercontent.com/trisglenanne9/coe-dashboard/main/docs/images/architecture-overview.svg)](https://github.com/trisglenanne9/coe-dashboard#how-it-works)

### [3 Ons Dashboard](https://github.com/trisglenanne9/3ons-dashboard)

On time, on budget and on point for an accounting firm's audit and tax jobs. It replaced a Power BI report: 29 sources the teams already keep are read, never changed, and one Python engine on Azure Functions rebuilds every figure on Refresh. Click any slice or team and every chart follows, down to the client; a warning appears when a source file fails or moves. Job statuses matched the old report 100% before go-live.

**[Try the demo](https://trisglenanne9.github.io/3ons-dashboard/)** (made-up data) · [How it's built](https://github.com/trisglenanne9/3ons-dashboard/blob/main/docs/ARCHITECTURE.md) · [User guide](https://github.com/trisglenanne9/3ons-dashboard/blob/main/docs/GUIDE.md)

[![Clicking a slice filters every chart, then a team opens to its clients](https://raw.githubusercontent.com/trisglenanne9/3ons-dashboard/main/docs/images/demo.gif)](https://github.com/trisglenanne9/3ons-dashboard)

### [AutoCount Bridge](https://github.com/trisglenanne9/autocount-bridge)

An outbound-only C# bridge that turns the AutoCount Accounting 2.2 desktop SDK into a safe job worker for a web app.

## Tools

Python · pandas · Azure Functions · Azure Static Web Apps · Azure Blob and Table Storage · Microsoft Graph · JavaScript · Chart.js · C# · GitLab CI

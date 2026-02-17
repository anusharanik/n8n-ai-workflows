# NASA Solar Flare Alert Automation (n8n)

## Project Overview
This n8n workflow automatically monitors solar flare activity using NASA's API and sends alerts if a significant flare is detected.

### Features
- Scheduled weekly check at Monday 9 AM
- Fetches solar flare data from NASA API
- Conditional routing based on flare class
- Sends alert messages using PostBin
- Includes setup instructions in workflow notes

## Key Concepts & Skills Demonstrated
By building this workflow, I gained hands-on experience in:

- **Starting workflows with trigger nodes** – scheduling and event-based triggers
- **Configuring credentials** – connecting APIs and services securely within n8n
- **Processing data** – parsing and transforming API responses
- **Representing logic in workflows** – using conditional nodes (`If`) and branching
- **Using expressions** – dynamic values, referencing previous node outputs, and automating calculations

### Tools Used
- [n8n](https://n8n.io/) - workflow automation platform
- [NASA API](https://api.nasa.gov/) - solar flare data
- [PostBin](https://postb.in/) - test webhook endpoint

### How to Import & Run
1. Import `nasa-solar-flare-alert.json` into your n8n instance.
2. Create NASA credentials in n8n.
3. Create a PostBin endpoint and enter the ID in the workflow.
4. Activate the workflow.
5. Workflow runs automatically every week, or manually using "Execute Workflow".


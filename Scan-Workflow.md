# Autostrada Scan Workflow

This document describes the end-to-end technical workflow of how Autostrada handles website performance scans, from scheduling to data processing and storage.

## Overview

The scan workflow in Autostrada involves multiple components working together to deliver comprehensive web performance insights. The process spans from the initial scan scheduling through the frontend, to the execution of scans by the plugin, to the processing and storage of results by the service backend.

## Workflow Stages

### 1. Scan Scheduling

**Components Involved:**
- Frontend
- Service Backend (Scheduler)

**Process:**
1. A user schedules a new scan through the frontend, either:
   - On-demand via the "Run Scan Now" button on a target's page
   - By setting up a recurring schedule (daily, weekly, etc.) for a target
   
2. The frontend makes a request to the backend service:
   ```
   POST /targets/:targetId/scans
   ```

3. The service backend:
   - Validates the request
   - Creates a new scan record in the database with status "pending"
   - If it's an on-demand scan, it's queued immediately
   - If it's a scheduled scan, the scheduling system stores the configuration

4. For scheduled scans, a cron job in the service backend runs every minute to:
   - Check for scans that need to be triggered based on their schedule
   - Queue those scans for execution

### 2. Scan Execution

**Components Involved:**
- Service Backend (Queue Manager)
- Plugin
- External API (Google PageSpeed Insights)

**Process:**
1. The Queue Manager in the service backend:
   - Retrieves queued "pending" scans
   - Updates the scan status to "running"
   - Sends a gRPC request to the plugin to perform the scan

2. The plugin:
   - Receives the scan request through gRPC
   - Calls the Google PageSpeed Insights API with the target URL
   - Requests both mobile and desktop strategies in parallel
   - Monitors the API calls for completion or failure

3. For each successful PageSpeed Insights API call, the plugin:
   - Receives raw JSON Lighthouse report data
   - Uploads the raw report to an S3 bucket
   - Extracts key metrics and performance scores

4. Upon completion of all API calls, the plugin:
   - Merges the data from mobile and desktop reports
   - Creates a simplified summary report
   - Returns the results to the service backend via gRPC

### 3. Results Processing

**Components Involved:**
- Plugin
- Service Backend (Results Processor)
- Database
- S3 Storage

**Process:**
1. The service backend receives the scan results from the plugin and:
   - Updates the scan status to "completed" (or "failed" if there were errors)
   - Parses the performance metrics and scores
   - Stores the detailed metrics in the database
   - Updates the target's latest scan information

2. The Results Processor then:
   - Compares the new scan results with historical data
   - Generates performance trend analysis
   - Identifies significant changes from previous scans
   - Creates automated recommendations based on the scan results

3. The database stores:
   - Core performance metrics (Web Vitals, etc.)
   - Performance scores for mobile and desktop
   - Links to the full reports in S3
   - Generated recommendations
   - Historical trend data

4. S3 storage contains:
   - Raw Lighthouse JSON reports
   - Merged reports
   - Any screenshots captured during the scan process

### 4. Notification

**Components Involved:**
- Service Backend (Notification Service)
- External Systems (via webhooks, if configured)
- Email Service

**Process:**
1. The Notification Service:
   - Determines if any alerts should be triggered based on scan results
   - Checks for performance score drops beyond configured thresholds
   - Prepares notification content

2. For configured alerts, the system:
   - Sends emails to subscribed users
   - Triggers webhook calls to external systems
   - Updates in-app notifications

3. Webhook notifications include:
   - Event type (scan.completed)
   - Scan ID and target information
   - Summary of results
   - Links to detailed reports

### 5. Dashboard Update

**Components Involved:**
- Service Backend (API)
- Frontend
- WebSocket Server (for real-time updates)

**Process:**
1. If the user is viewing the dashboard when a scan completes:
   - WebSocket connection pushes real-time updates
   - Dashboard components refresh to show new data

2. When a user visits the dashboard after scan completion:
   - Frontend makes API requests to fetch the latest scan data
   - Charts and metrics display the most recent results
   - Performance trends are updated with the new data point

## Data Flow Diagram

```mermaid
flowchart LR
    FE[Frontend]
    SVC[Service]
    PLG[PageSpeed Plugin]
    API[Google PageSpeed API]
    WS[WebSocket Server]
    DB[Database - PostgreSQL]
    S3[S3 Storage]

    FE <--> SVC
    SVC <--> PLG
    PLG --> API
    API --> PLG
    SVC --> WS
    SVC --> DB
    SVC --> S3
    DB --> S3
    S3 --> DB
```

## Error Handling

### API Call Failures
- If the PageSpeed Insights API is unavailable:
  - The plugin retries the request up to 3 times with exponential backoff
  - After 3 failures, the scan is marked as "failed" with an appropriate error message

### Timeout Handling
- Scans have a maximum execution time of 5 minutes
- If a scan exceeds this time:
  - The plugin terminates the operation
  - The scan is marked as "failed" with a timeout message
  - An alert is generated for the operations team

### Partial Successes
- If one strategy succeeds (e.g., mobile) but another fails (e.g., desktop):
  - The successful results are still stored
  - The scan is marked as "partial_success"
  - The frontend displays available results with a notification about the partial failure

## State Machine

The scan process follows a state machine pattern with the following states:

- **Pending**: Initial state, scan is scheduled but not started
- **Running**: Scan is actively being executed
- **Processing**: Scan completed, results are being processed
- **Completed**: Scan finished successfully, results available
- **Failed**: Scan encountered an error
- **Partial_Success**: Scan completed with some results missing

## Performance Considerations

- The plugin is designed to handle multiple concurrent scans
- Rate limiting is implemented to avoid overwhelming the PageSpeed Insights API
- Large result files are streamed directly to S3 rather than loaded into memory
- Database interactions use connection pooling for efficiency
- WebSocket updates are batched when many scans complete simultaneously

## Security Measures

- All API calls use HTTPS
- S3 objects have appropriate encryption at rest
- The plugin only accepts requests from authorized service instances
- The gRPC connection between service and plugin is secured
- API keys and credentials are stored in environment variables, not in code

## Monitoring and Debugging

Each step in the workflow emits structured logs with correlation IDs that allow tracking a scan request through the entire system. Key events are also stored in a dedicated audit log table for troubleshooting.

## Extending the Workflow

The workflow is designed to be extensible:

1. New scan strategies can be added to the plugin
2. Additional data sources can be integrated
3. The recommendation engine can be enhanced with new rules
4. Custom notification channels can be implemented

## Common Troubleshooting

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Scan stuck in "running" | Plugin crashed during execution | Check plugin logs, restart if necessary |
| High failure rate | PageSpeed API quota exceeded | Check API usage and increase quota |
| Slow scan execution | Large website or network latency | Adjust timeout settings or scan during off-peak hours |
| Missing metrics | API changed its response format | Update plugin to handle new response format |
| S3 upload failures | Permissions issue | Verify IAM roles and policies |

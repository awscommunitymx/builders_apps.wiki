## Problem Statement

During the AWS Community Day event, we need an efficient check-in process that captures attendee information and prints personalized badges. With multiple printer stations, it is necessary to ensure that each station directs print jobs to the correct queue for its assigned printer.

### Simplified Workflow
- Each station (computer or phone) is pre-configured to handle a specific printer.
- The station writes attendee information directly to its respective SQS queue.
- The system marks the attendee as checked in within Eventbrite, but Eventbrite no longer sends a webhook to trigger further actions.

## Updated Architecture

![Device-Printer Station Queue System](https://via.placeholder.com/800x400?text=Device-Printer+Station+Queue+System)

### Key Components

1. **Station Application**
   - Used by volunteers to check in attendees
   - Pre-configured to write to a specific SQS queue
   - Sends attendee information (e.g., name, badge details) to the queue
   - Marks the attendee as checked in within Eventbrite

2. **Printer-Specific SQS Queues**
   - Each station writes directly to its assigned queue
   - One queue per physical printer
   - Simplifies load management and ensures correct routing

3. **Printer Client Software**
   - Runs on each printer station
   - Polls the assigned SQS queue
   - Renders and prints badges
   - Reports printer and job status for monitoring

## Simplified Check-in Process

1. Attendees arrive at the event check-in station.
2. Volunteers use a pre-configured device (computer or phone) to:
   - Search for the attendee in Eventbrite
   - Check them in within Eventbrite
   - Send badge information directly to the printer's SQS queue
3. The printer client software retrieves the job from the queue and prints the badge.

### Architecture Diagram

```mermaid
flowchart TD
    A[Attendee Arrives] --> B[Volunteer at Check-in Station]
    B --> C[Check-in App on Device 1]
    B --> D[Check-in App on Device 2]
    B --> E[Check-in App on Device 3]
    C --> F[Mark as Checked-in in Eventbrite]
    C --> G[Send Badge Info to Queue 1]
    D --> F
    D --> H[Send Badge Info to Queue 2]
    E --> F
    E --> I[Send Badge Info to Queue 3]
    G --> J[(SQS Queue for Printer 1)]
    H --> K[(SQS Queue for Printer 2)]
    I --> L[(SQS Queue for Printer 3)]
    J --> M[Printer 1 Worker]
    K --> N[Printer 2 Worker]
    L --> O[Printer 3 Worker]
    M --> P[Print Badge 1]
    N --> Q[Print Badge 2]
    O --> R[Print Badge 3]
```

## Configuration Details

1. **Station Setup**
   - Each station is pre-configured with:
     - SQS queue name for its assigned printer
     - Eventbrite API credentials for check-in
   - Volunteers only need to operate the app without selecting printers.

2. **Printer Queue Management**
   - SQS queues are created during setup, one per printer.
   - Each queue handles jobs exclusively for its assigned printer, ensuring simplicity and reliability.

3. **Printer Client Software**
   - Polls the assigned queue at regular intervals.
   - Processes badge information and sends it to the printer.
   - Monitors printer status and logs errors for troubleshooting.

## Advantages

- **Eliminates Webhook Dependency**: Eventbrite no longer sends webhooks, reducing external dependencies.
- **Simplified Workflow**: Each station directly writes to its printer queue, removing intermediate steps.
- **Improved Reliability**: Dedicated printer queues ensure that jobs are routed correctly without additional logic.
- **Load Isolation**: Each station operates independently, reducing the risk of bottlenecks.

## Implementation Tasks

1. Develop the check-in application for stations.
2. Configure printer-specific SQS queues.
3. Implement printer client software to poll queues and print badges.
4. Integrate Eventbrite API for attendee check-in.
5. Test end-to-end workflow with multiple stations and printers.
6. Monitor and log queue and printer operations.

## Future Enhancements

- Add monitoring dashboards for queue depths and printer status.
- Implement retry mechanisms for failed print jobs.
- Introduce a fallback mechanism for printer failures.
- Optimize polling intervals for printer software.

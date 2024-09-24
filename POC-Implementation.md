# High-Level Architecture:
## Frontend:
***Framework:*** React with TypeScript for building the user interface.
***Charting Library:*** Used chart.js and react-chartjs-2 to visualize CPU load over time.
***State Management:*** Utilized useState and useEffect hooks to manage state and poll data every 10 seconds.

### Key Features:

A simple user interface displaying a real-time chart of CPU load, updating every 10 seconds.
The chart shows a 10-minute window of CPU load data.
Alerts are displayed when:
The CPU load exceeds 1 for more than 2 minutes.
The CPU load drops below 1 after being high for more than 2 minutes.
Tracks CPU load spikes and recovery occurrences, including timestamps for each event.


## Backend:
****Framework:**** Node.js with Express for building the API.
**System Module:** The built-in os module is used to retrieve CPU load data.
**API Endpoints:** Three versioned API endpoints are exposed:
**Current CPU Load:** Returns the current normalized CPU load data.
**Alert Data:** Returns data on CPU load alerts.
**Historical Data:** Provides CPU load data over the past 10 minutes.

## Data Handling:

The frontend polls these API endpoints every 10 seconds.
The backend stores CPU load data in an array with timestamps, maintaining a sliding window of data points for the last 10 minutes (60 data points).

## Alerting Logic:

An alert is triggered when the CPU load exceeds 1 for more than 2 minutes.
A recovery alert is triggered when the CPU load drops below 1 for more than 2 minutes.
CPU load data is normalized based on the number of CPUs.

## Testing:
**Testing Framework:** Jest is used to write tests for the alerting logic.
## Test Cases:
Simulate CPU load exceeding the threshold and verify that an alert is generated after the 2-minute mark.
Simulate CPU load dropping below the threshold and confirm recovery alert generation after 2 minutes.
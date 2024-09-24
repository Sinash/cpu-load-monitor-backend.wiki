# CPU Load Monitoring Web Application - POC

This project is a Proof of Concept (POC) for a CPU Load Monitoring Web Application that provides data visualization and alerting for high CPU loads.

---

## High-Level Architecture

### Frontend

#### Framework:
- **React with TypeScript**: Used to build the user interface.

#### Charting Library:
- **chart.js** and **react-chartjs-2**: Utilized for visualizing CPU load over time.

#### State Management:
- **useState** and **useEffect**: Employed to manage state and poll data every 10 seconds.

#### Key Features:
- A real-time chart that updates every 10 seconds, displaying a **10-minute window** of CPU load data.
- **Alerts** are triggered when:
  - The CPU load exceeds **1** for more than **2 minutes**.
  - The CPU load drops below **1** after being high for more than 2 minutes.
- Tracks CPU load **spikes** and **recovery occurrences**, along with their timestamps.

---

### Backend

#### Framework:
- **Node.js with Express**: Used to build the API.

#### System Module:
- The built-in **os** module: Used to retrieve CPU load data.

#### API Endpoints:
The following versioned API endpoints are exposed:
1. **/api/v1/cpu-load**: Returns the current normalized CPU load data.
2. **/api/v1/alerts**: Provides data on CPU load alerts.
3. **/api/v1/history**: Supplies CPU load data over the past 10 minutes.

---

## Data Handling

- The frontend polls the API endpoints every **10 seconds**.
- The backend stores CPU load data in an array with timestamps, maintaining a **sliding window** of the last 10 minutes (60 data points).

---

## Alerting Logic

- **Alert Trigger**: When the CPU load exceeds **1** for more than **2 minutes**.
- **Recovery Trigger**: When the CPU load drops below **1** for more than **2 minutes**.
- CPU load data is **normalized** based on the number of CPUs.

---

## Testing

### Testing Framework:
- **Jest** is used to write and run tests for the alerting logic.

### Test Cases:
1. Simulate CPU load exceeding the threshold and verify that an alert is generated after the **2-minute** mark.
2. Simulate CPU load dropping below the threshold and confirm that a recovery alert is generated after **2 minutes**.

---

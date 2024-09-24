# Welcome to the CPU Load Monitor - Backend wiki!

If we are to extending this CPU Load Monitoring application for production, several improvements would focus on scalability, performance, reliability, and user experience. Below is a breakdown of how we can enhance the design:

## 1. Scalability and Real-time Data Streaming
In production, the application may need to handle data collection and alerting from multiple systems, not just a single computer. To achieve this:

### Distributed Monitoring: 
Instead of monitoring only the local system, we could extend the backend to allow monitoring multiple machines across a network. This could be achieved using agents on each machine that send load data to a centralized server. We can also think about adding in a queuing service in front of the centralized server.

### Real-Time Data Updates: 
Rather than relying on polling every 10 seconds, I would implement WebSockets for real-time updates. This would reduce the need for continuous polling and make the system more responsive, particularly when tracking heavy CPU load events.

### Horizontal Scaling: 
Backend and Frontend services can be scaled horizontally using a containerized environment through dockerization and orchestration using Kubernetes, AWS Fargate, or Google Cloud Run. Multiple instances of the application can run concurrently through a Load Balancer to handle increased traffic or data load.

## 2. Persistence and Historical Data
Currently we keep data in memory, but production applications would require historical data to be stored in a database:

### Database for Historical Data: 
Implement a time-series database such as to store CPU load data. This would enable users to analyze CPU performance trends over time, beyond the 10-minute window across multiple servers.

### Efficient Data Retention: 
Configure data retention policies for efficient storage of long-term CPU load data. For instance, older data could be aggregated into hourly or daily summaries, reducing the storage footprint while maintaining useful insights.

## 3. Improved Alerting and Notification System
In production, more robust alerting would be necessary to ensure prompt notifications about CPU load issues:

### Customizable Alert Thresholds: 
Allow users to customize CPU load thresholds per server.

### Alert Channels: 
Extend alerts to multiple channels such as email, SMS, or even Slack notifications. This can be implemented using services like Twilio for SMS or AWS SNS for push notifications.

## 4. Circuit Breaker Pattern
To prevent overwhelming the backend during high CPU loads or failures, I’d implement a circuit breaker pattern, which stops requests if the backend is under strain and retries later.

## 5. Security and Authentication:
Currently I have used only a basic auth to protect the backend-end. We could add in a JWT token based authentication including role based authentication. Also make sure the the basic securities are in place like serving through https, enabling helmet etc.
## 6. CI/CD Pipeline
Add CI/CD pipeline for streamlining the development and deployment process
## 7. User Experience (UX) Enhancements

### Data Visualization Enhancements: 
For production, the application could offer more sophisticated charts, such as customizable time ranges (e.g., last hour, last day) or the ability to zoom into specific periods of CPU load activity like we see in newRelic

### Performance Optimization: 
Optimize the frontend by implementing lazy loading for components and code splitting to reduce the application’s load time, especially when dealing with large amounts of historical data.
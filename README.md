# Cloud Infrastructure Monitoring & Incident Response System

**Google Cloud Platform | Cloud Infrastructure | Observability | Incident Response**

**Author:** Dinesh Kumar  
**Project Type:** Independent Cloud Computing Portfolio Project  
**Completed:** December 2026

---

## Project Overview

I developed this project to gain hands-on experience with cloud infrastructure monitoring, application availability, and incident response using Google Cloud Platform (GCP).

As a Management Information Systems graduate continuing my education in cloud computing, I wanted to apply my academic knowledge to a practical environment outside of structured coursework and guided cloud labs.

The project involved deploying a cloud-hosted web server, configuring infrastructure monitoring and automated alerting, simulating operational failures, and validating the recovery process.

My primary objective was to better understand how cloud operations teams identify, investigate, and respond to infrastructure and application-related incidents.

## Business Use Case

Application availability and infrastructure reliability are important to organizations that depend on cloud-based services for their daily operations.

Without effective monitoring, issues such as excessive resource utilization or application outages may go unnoticed, potentially affecting business operations and the end-user experience.

This project explores how cloud monitoring, centralized logging, and automated notifications can improve operational visibility and support a structured incident response process.

Although implemented on a small scale, the environment reflects foundational practices used in cloud operations, infrastructure support, and IT service management.

## Technologies and Services

| Technology | Application within the Project |
|---|---|
| Google Compute Engine | Virtual machine deployment and administration |
| Virtual Private Cloud (VPC) | Custom network infrastructure |
| Identity-Aware Proxy (IAP) | Secure remote access |
| Cloud IAM | Identity and access management |
| Cloud Monitoring | Infrastructure performance and availability monitoring |
| Cloud Logging | Centralized log collection and investigation |
| Google Cloud Ops Agent | System metrics and application log collection |
| Cloud Alerting | Automated incident detection and notifications |
| Uptime Checks | Web server availability monitoring |
| Cloud Billing | Budget configuration and cost awareness |
| Debian Linux | Operating system administration |
| Nginx | Web server deployment |
| Google Cloud CLI | Cloud resource configuration and management |
| stress-ng | CPU workload simulation |

## Cloud Architecture

The environment was designed around a single Compute Engine virtual machine deployed within a custom VPC network.

I chose a lightweight infrastructure configuration to focus on monitoring, troubleshooting, and operational reliability while maintaining awareness of cloud resource costs.

| Infrastructure Component | Configuration |
|---|---|
| Cloud provider | Google Cloud Platform |
| Region | us-central1 |
| Availability zone | us-central1-a |
| Virtual machine | monitoring-vm |
| Machine type | e2-micro |
| Operating system | Debian Linux |
| Network | Custom VPC |
| Application | Nginx web server |
| Remote access | SSH through Identity-Aware Proxy |
| Monitoring | Cloud Monitoring and Ops Agent |
| Notification method | Email |

## Project Implementation

### Phase 1: Infrastructure Deployment

I began by creating a dedicated Google Cloud project and establishing a budget to maintain visibility into resource consumption.

I then configured a custom VPC network, subnet, and firewall rules before deploying a Compute Engine virtual machine.

Identity-Aware Proxy was used for SSH access, allowing me to administer the virtual machine without exposing SSH access broadly to the public internet.

After establishing connectivity, I installed Nginx and verified that the web server was functioning correctly.

### Phase 2: Monitoring and Observability

Once the infrastructure was operational, I configured Google Cloud Monitoring and installed the Google Cloud Ops Agent to collect system metrics and application logs.

I created a monitoring dashboard to observe infrastructure performance and configured global HTTP uptime checks to evaluate web server availability at 60-second intervals.

This phase helped me understand the relationship between infrastructure metrics, application health, and centralized logging.

### Phase 3: Automated Alerting

I configured two alert policies to monitor different types of operational issues:

- High CPU utilization.
- Nginx web server availability failure.

Email notification channels were configured to provide visibility into detected incidents and subsequent recovery events.

The application availability policy also included a documented incident response runbook to provide guidance when an alert was triggered.

### Phase 4: CPU Performance Testing

To evaluate infrastructure monitoring, I simulated increased CPU utilization using stress-ng.

During the test, I observed changes in CPU utilization through Cloud Monitoring and verified that the configured alert policy successfully detected the elevated workload.

After the workload returned to normal, the monitoring incident closed.

This exercise demonstrated how resource utilization metrics can be used to identify potential infrastructure performance issues.

### Phase 5: Application Outage Simulation

To evaluate application-level monitoring, I intentionally stopped the Nginx service while keeping the underlying virtual machine operational.

This allowed me to simulate an application outage without shutting down the infrastructure itself.

The incident response process involved:

1. Verifying normal application availability.
2. Stopping the Nginx service.
3. Confirming the HTTP connection failure.
4. Observing failed global uptime checks.
5. Receiving an automated critical alert notification.
6. Restarting the Nginx service.
7. Verifying a successful HTTP 200 OK response.
8. Confirming monitoring incident closure.
9. Receiving an automated recovery notification.

The successful completion of this process validated the monitoring and incident response workflow from initial failure detection through service restoration.

## Incident Response Results

The final application outage simulation was conducted on December 15, 2026, following adjustments to the alert policy configuration.

### Incident Timeline

All timestamps are recorded in Eastern Standard Time (EST).

| Event | Recorded Time |
|---|---|
| Simulated application outage | 3:30:09 PM |
| Critical incident detected | 3:31:51 PM |
| Application recovery verified | 3:32:58 PM |
| Monitoring incident closed | 3:35:04 PM |

### Observed Performance

| Performance Indicator | Result |
|---|---|
| Time to detect application failure | 1 minute 42 seconds |
| Detection to verified service recovery | 1 minute 7 seconds |
| Total simulated outage-to-recovery interval | 2 minutes 49 seconds |
| Alert duration reported by Google Cloud | 3 minutes 12 seconds |
| Critical email notification | Successfully received |
| Recovery email notification | Successfully received |
| Final active incidents | 0 |
| Application health verification | HTTP 200 OK |

The results confirmed that the monitoring environment could detect an application failure, generate an automated notification, and recognize service recovery following manual remediation.

These measurements represent a controlled test within a personal cloud environment rather than production-level service performance.

## Troubleshooting and Configuration Improvements

One of the most valuable learning experiences occurred during the initial application outage simulation.

Although the Nginx service had been successfully restored, the monitoring incident remained open longer than expected.

Rather than treating the successful HTTP response as the only indicator of recovery, I investigated the alert policy configuration to understand why the monitoring system continued reporting an active incident.

During this investigation, I identified a 20-minute metric alignment window as a likely contributor to the delayed incident closure.

I adjusted the alignment window to one minute and repeated the outage simulation to evaluate the updated configuration.

The subsequent test demonstrated a more responsive incident detection and closure process.

This experience helped me understand that effective cloud monitoring involves more than enabling alerts. Metric aggregation, evaluation windows, thresholds, and notification settings all influence how operational incidents are detected and resolved.

## Incident Response Runbook

To support a consistent response process, I documented the following procedure within the application availability alert policy:

1. Verify the current Nginx service status.
2. Investigate relevant application and system logs.
3. Restart the Nginx service when appropriate.
4. Validate application availability through an HTTP request.
5. Confirm global uptime recovery.
6. Verify monitoring incident closure and recovery notification.

The runbook provides a repeatable approach to investigating and resolving similar application availability incidents.

## Key Learning Outcomes

Through this project, I developed a stronger practical understanding of:

- Deploying and administering cloud infrastructure.
- Configuring virtual networks and firewall rules.
- Establishing secure remote access using IAP.
- Managing Linux-based cloud resources.
- Monitoring infrastructure performance and application availability.
- Interpreting cloud metrics and centralized logs.
- Configuring and validating automated alert policies.
- Investigating operational incidents.
- Understanding metric aggregation and alert evaluation behavior.
- Validating application recovery.
- Maintaining awareness of cloud resource costs.
- Documenting technical procedures and project outcomes.

The project also reinforced the importance of approaching technical problems systematically, validating configuration changes, and using monitoring data to support troubleshooting decisions.

## Project Documentation

Supporting materials for this project will include:

- Cloud architecture diagram.
- Detailed technical project report.
- Infrastructure implementation screenshots.
- Monitoring and alerting configurations.
- Incident detection and recovery evidence.
- Deployment and testing commands.
- Incident response runbook.

These materials are intended to document both the implementation process and the observed results of the project.

## Future Improvements

While the current implementation focuses on a single virtual machine, the environment could be expanded to explore additional cloud operations concepts.

Potential improvements include:

- Automating infrastructure deployment using Terraform.
- Implementing automated service remediation.
- Expanding monitoring across multiple virtual machines.
- Introducing load balancing and high availability.
- Establishing Service Level Objectives (SLOs).
- Integrating notifications with incident management platforms.
- Developing more comprehensive operational dashboards.

These enhancements represent opportunities for continued learning and future portfolio development.

## Conclusion

This project allowed me to move beyond guided cloud labs and apply my knowledge within an independently configured Google Cloud environment.

By deploying infrastructure, configuring monitoring, simulating failures, investigating alert behavior, and validating recovery, I gained a more practical understanding of the responsibilities associated with cloud operations and infrastructure support.

The experience also helped me connect my Management Information Systems background with cloud computing by considering both the technical implementation and the business importance of application reliability.

I intend to build upon this foundation through additional cloud projects involving infrastructure automation, networking, security, and operational reliability.

---

## About the Author

**Dinesh Kumar**

- B.B.A. in Management Information Systems — University of Georgia
- Postgraduate Program in Cloud Computing: Leveraging GenAI — UT Austin McCombs (In Progress)
- AWS Certified Cloud Practitioner
- AWS Certified AI Practitioner
- Google Cloud Certified Cloud Digital Leader

Currently developing hands-on experience in cloud infrastructure, cloud operations, enterprise technology, and IT systems through independent projects and continued professional education.

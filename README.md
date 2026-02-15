# Risk & Behaviour Monitoring System

## How the System Works

The Risk and Behaviour Monitoring System is a SQL Server-based security solution that detects, tracks, and responds to suspicious user activities in real-time. It functions as an automated monitoring system that watches every user action, calculates risk scores based on predefined rules, and takes appropriate action when potential threats are detected.

## Core Concept

Think of this system as a smart security guard for your database. Just as a security guard watches people entering a building, monitors their behavior, and raises alarms when something looks wrong, this system watches every user action, evaluates whether that action is normal or suspicious, and automatically responds to potential threats without requiring constant human supervision.

## The Process Flow

The system operates through a continuous cycle that begins whenever a user performs any action within your application. When a user logs in, views data, downloads files, or makes changes to records, that action is immediately captured and recorded in the database. The system then analyzes this action against a set of predefined rules that define what constitutes normal versus suspicious behavior.

Based on this analysis, the system calculates a risk score for the action. This score determines how concerned the system should be about what just happened. If the risk score exceeds certain thresholds, the system creates an alert to notify administrators. In cases of very high risk, the system may automatically block the user to prevent any further potentially harmful actions. All of this information is then compiled into reports that help administrators understand overall risk patterns and trends.

## Risk Scoring Explained

Every action in the system receives a risk score that falls into one of four categories. Actions scoring between zero and three are considered low risk and are simply logged without any further action. These represent normal, everyday activities that pose no threat to the system. Actions scoring between four and six are medium risk and trigger alerts that notify supervisors so they can review what happened. Actions scoring between seven and nine are high risk and generate immediate alerts that may result in temporary blocking while the situation is investigated. Actions scoring ten or above are critical and trigger automatic user blocking with immediate notification to administrators, ensuring that serious threats are contained as quickly as possible.

The risk score itself is calculated using a formula that takes multiple factors into account. The system considers the weight of the rule that was violated, how many times the violation occurred, the role of the user involved, and that user's history of previous alerts. This comprehensive approach ensures that a single mistake by a normally trustworthy user is treated differently from repeated suspicious behavior by someone with a history of problems.

For example, if a rule about rapid data access has a weight of two point five, and a user downloads ten files within a short period, that contributes twenty-five points before any multipliers are applied. If that user is a manager, their role multiplier of one point five increases the score to thirty-seven point five. If they have a history of previous alerts, a history multiplier of one point three would further increase the score to forty-eight point seven five. This final score of forty-eight point seven five clearly falls into the critical category and would trigger immediate action.

## Key Components

The system is built around several interconnected components that work together to provide comprehensive monitoring. The Users table stores information about each person who can access the system, including their role, department, and current risk level. The UserRoles table defines different roles and assigns risk multipliers to each, recognizing that actions by administrators or managers have greater potential impact than actions by regular users.

The UserSessions table tracks every login and logout, recording details like IP addresses, device information, and geographic locations. This helps identify unusual patterns such as someone logging in from multiple locations simultaneously or accessing the system at times when they normally would not.

The UserActivities table is the heart of the monitoring system, recording every action users perform. Each record includes what was done, when it happened, where it came from, and what risk score was assigned. This creates a complete audit trail that can be reviewed at any time.

The RiskRules table contains all the rules that define suspicious behavior. These rules cover scenarios like multiple failed login attempts, unusual login times, rapid data access, logins from new locations, mass downloads, access to sensitive data, after-hours transactions, high-value transactions, and logins from new devices. Each rule has configurable parameters that determine how much weight it carries and what threshold triggers an alert.

When rules are violated, the RiskAlerts table stores records of every alert generated. This includes information about who triggered the alert, which rule was violated, what activity caused it, the calculated risk score, and whether the alert has been resolved. This provides a complete history of all security incidents for review and analysis.

The BehaviorPatterns table builds profiles of normal user behavior over time, storing patterns for login times, common locations, typical devices, and usual activity volumes. This allows the system to learn what is normal for each user and flag deviations that might indicate compromised accounts or insider threats.

When users need to be blocked, the BlockedUsers table manages all blocks, recording who was blocked, why, and when the block will expire. This ensures that blocked users cannot access the system while allowing for automatic unblocking after appropriate periods.

Finally, the RiskHistory table maintains long-term records of user risk scores, enabling trend analysis and helping identify users whose risk profile is changing over time.

## Real-World Scenarios

To understand how this works in practice, consider a few examples. A normal employee working regular hours from the office, viewing customer records and updating files as part of their job, will generate consistently low risk scores. The system simply records these activities without raising any alerts, allowing the employee to work normally while maintaining an audit trail.

Now consider what happens when an account is compromised. An attacker who gains access to a user's credentials might log in at two in the morning from a different country, rapidly view thousands of customer records, download sensitive data, and try to delete audit logs. Each of these actions would trigger multiple rules, quickly building a critical risk score. The system would immediately block the account, notify administrators, and preserve detailed records for forensic investigation.

Another scenario involves a legitimate emergency where an employee needs to access the system outside normal hours. The system would detect the unusual login time and create a medium severity alert. A manager would receive notification, contact the employee to verify the situation, and then resolve the alert after confirming the access was legitimate. This shows how the system flags unusual activity while allowing for human judgment and override when appropriate.

## Automated Responses

One of the most powerful features of the system is its ability to respond automatically to threats. When risk scores reach critical levels, the system can automatically block users, preventing them from taking any further actions. This immediate response can stop data breaches in progress and limit the damage from compromised accounts.

The system can also be configured to send email notifications to administrators when certain thresholds are reached, ensuring that security personnel are aware of potential threats as soon as they are detected. All of these automated responses are logged and tracked, creating a complete record of how each incident was handled.

## Reports and Monitoring

The system includes several views that make it easy to monitor risk in real-time and generate reports for analysis. The real-time dashboard shows current active alerts, critical issues requiring immediate attention, recent activity levels, and the most recent alert details. This gives administrators an at-a-glance view of the current security status.

The active alerts view lists all unresolved alerts with details about the users involved, the severity of each alert, and how long each has been active. This helps ensure that no alerts are overlooked and that all potential threats are being addressed.

The user risk summary provides an overview of all users, showing their current risk levels, recent alert counts, and account status. This is useful for periodic audits and identifying users who may need additional monitoring or training.

The various reports available show trends over time, identifying which types of risks are most common, which users generate the most alerts, and how risk levels are changing across the organization. This information can inform security training, policy decisions, and resource allocation.

## Benefits

Implementing this system provides several important benefits. Automated monitoring works around the clock without requiring human attention, ensuring that potential threats are never missed due to staffing limitations. Immediate response capabilities can block threats in real-time, preventing or minimizing damage from security incidents. The pattern learning mechanism makes the system increasingly accurate over time, reducing false positives while improving detection of genuine threats. Complete audit trails provide valuable information for investigations and help meet compliance requirements for security monitoring. Regular reporting helps organizations understand their risk landscape and make informed decisions about security investments and policies.

The system is flexible and configurable, allowing organizations to tailor it to their specific needs and risk tolerance. Rules can be adjusted, thresholds can be tuned, and responses can be customized to match the unique requirements of each environment. This ensures that the system provides appropriate protection without generating excessive noise or interfering with legitimate business activities.

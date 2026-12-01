\# Week 3 Day 2 – BPM Flowchart



\## Lead-to-Customer Process



```mermaid

flowchart TD

&#x20;   A(\[Start]) --> B\[Create Lead]

&#x20;   B --> C\[Review Lead Details]

&#x20;   C --> D\[Create Opportunity]

&#x20;   D --> E\[Create Account]

&#x20;   E --> F\[Create Contact]

&#x20;   F --> G\[Schedule Follow-up Activity]

&#x20;   G --> H{Opportunity Won?}

&#x20;   H -->|Yes| I\[Update Stage: Closed Won]

&#x20;   H -->|No| J\[Continue Follow-up]

&#x20;   J --> G

&#x20;   I --> K(\[End])

```



\## Process Explanation



1\. Start by creating a Lead in EspoCRM.

2\. Review the Lead's contact and business information.

3\. Create an Opportunity for the potential business deal.

4\. Create or associate the customer Account.

5\. Create the Contact associated with the Account.

6\. Schedule a follow-up activity using Task or Meeting.

7\. If the deal is successful, update the Opportunity stage to Closed Won.

8\. If the deal is not yet successful, continue follow-up activities.



\*\*Note:\*\* This is a manually documented business process flow based on the practical demonstration. It is not an existing configured BPM process in the instance.


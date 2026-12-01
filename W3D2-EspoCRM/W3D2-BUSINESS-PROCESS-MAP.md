\# Week 3 – Day 2: EspoCRM Business Process Map



\## 1. Objective

Document the Lead-to-Customer business process in EspoCRM, including entities, important fields, activities and REST API endpoints.



\## 2. Business Process Flow



Lead → Opportunity → Account \& Contact → Follow-up Activity → Closed Won



\## 3. Process Mapping



| Stage | EspoCRM Entity | Important Fields | API Endpoint |

|---|---|---|---|

| Lead Creation | Lead | First Name, Last Name, Status, Email, Phone, Source | GET /api/v1/Lead |

| Opportunity | Opportunity | Name, Amount, Stage, Close Date | GET /api/v1/Opportunity |

| Customer Creation | Account | Name, Website, Industry, Address | GET /api/v1/Account |

| Contact Creation | Contact | First Name, Last Name, Email, Phone, Account | GET /api/v1/Contact |

| Follow-up | Task / Meeting | Name, Status, Date Start, Date End, Priority | GET /api/v1/Task |

| Closure | Opportunity | Stage = Closed Won, Amount | GET /api/v1/Opportunity |



\## 4. Practical Process Demonstration



The following process was manually demonstrated in the EspoCRM instance:



1\. Created Lead: Asha Sharma.

2\. Created Account: Demo Technologies.

3\. Created Opportunity: Demo Technologies CRM Deal.

4\. Set Opportunity Amount to 50,000.

5\. Created a Contact associated with the customer.

6\. Created Meeting: Follow-up Call – CRM Demo.

7\. Updated Opportunity Stage to Closed Won.



\## 5. API Inspection Results



API base URL: `/api/v1/`



| API Entity | Method | Result |

|---|---|---|

| Lead | GET | Successful – 20 records available |

| Contact | GET | Successful |

| Task (Activity) | GET | Successful – 2 records available |

| Meeting | GET | 403 Forbidden |

| Call | GET | 403 Forbidden |



The API User could access Lead, Contact and Task records. Meeting and Call requests returned HTTP 403 Forbidden, indicating insufficient permissions for those entities.



\## 6. Workflow Analysis



Administration → Workflow was inspected.



Result: No existing Workflow records were available in the instance. Therefore, three existing workflow rules could not be documented.



\## 7. BPM Analysis



Processes section was inspected.



Result: No existing BPM process records were available. A manually documented business process flow is included in this document; it is not represented as an existing configured BPM process.



\## 8. Reporting Engine Analysis



Two existing reports were inspected.



\### Report 1: Calls by Month

\- Type: Grid

\- Entity: Call

\- Filter: Current Year

\- Group By: Month of Date End

\- Column: Count

\- Sorting: Count – Ascending

\- Chart: Line



\### Report 2: Contacts New

\- Existing Contacts New report was opened and its report structure and displayed fields were inspected.

\- Displayed fields included Email, Name, Account, Created At and Assigned User.



\## 9. Evidence



Screenshots captured:

\- Lead, Opportunity, Account and Contact process

\- Follow-up Meeting and Closed Won stage

\- Workflow – No Data

\- BPM Processes – No Data

\- Calls by Month and Contacts New reports

\- API User configuration

\- Lead API response

\- Contact API response

\- Task API response



\## 10. Conclusion



The Lead-to-Customer process was demonstrated in EspoCRM. Three API endpoints (Lead, Contact and Task) returned successful responses. Workflow and BPM sections were inspected, but no existing records were available in the instance. Two reports were inspected and documented.


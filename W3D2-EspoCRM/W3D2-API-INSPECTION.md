\# Week 3 Day 2 – API Inspection Evidence



\## API Configuration

\- Platform: EspoCRM Cloud

\- API Version: v1

\- Authentication: API Key

\- Method used: GET

\- Base path: `/api/v1/`



\## 1. Lead API

\- Endpoint: `GET /api/v1/Lead?maxSize=3`

\- Result: Successful (HTTP 200)

\- Records available: 20

\- First 3 records retrieved successfully.



\## 2. Contact API

\- Endpoint: `GET /api/v1/Contact?maxSize=3`

\- Result: Successful

\- Contact records retrieved successfully.



\## 3. Activity API – Task

\- Endpoint: `GET /api/v1/Task?maxSize=3`

\- Result: Successful (HTTP 200)

\- Records available: 2

\- Task records retrieved successfully.



\## Additional Permission Checks



\### Meeting

\- Endpoint: `GET /api/v1/Meeting?maxSize=3`

\- Result: HTTP 403 Forbidden



\### Call

\- Endpoint: `GET /api/v1/Call?maxSize=3`

\- Result: HTTP 403 Forbidden



\## Conclusion

Three API endpoints (Lead, Contact and Task) were successfully inspected. Task was used as the Activity endpoint. Meeting and Call requests returned HTTP 403 Forbidden, indicating that the configured API user's role did not have sufficient access to those entities.



Screenshots were captured for the successful Lead, Contact and Task API responses. No API keys or credentials are included in this document.


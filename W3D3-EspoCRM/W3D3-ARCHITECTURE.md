# W3D3 — EspoCRM Architecture Analysis

## 1. Core Framework
Path: application/Espo/Core/

The Core directory contains the main framework components, including API, authentication, request handling and other shared services.

## 2. API Layer
Path: application/Espo/Core/Api/

RouteProcessor handles API request processing, authentication, controller/action resolution and response handling.

## 3. ORM Layer
Path: application/Espo/ORM/

EntityManager is the central access point for ORM operations. It coordinates entity creation, query building, query execution and database-related services.

## 4. CRM Module
Path: application/Espo/Modules/Crm/

The CRM module contains controllers, entities, hooks, jobs, resources and business tools.

## 5. Opportunity Sales Report
Backend:
application/Espo/Modules/Crm/Tools/Opportunity/Report/SalesByMonth.php

Controller:
application/Espo/Modules/Crm/Controllers/Opportunity.php

Frontend:
client/modules/crm/src/views/dashlets/sales-by-month.js

Metadata:
application/Espo/Modules/Crm/Resources/metadata/dashlets/SalesByMonth.json

## 6. Data Flow
1. The frontend dashlet requests the Sales by Month report.
2. The Opportunity controller receives the request.
3. The controller checks access permissions and reads date filter parameters.
4. DateRange calculates the requested date range.
5. SalesByMonth builds and executes the report query through EntityManager.
6. The backend returns keyList and dataMap.
7. The frontend prepares and displays the chart.

## 7. Architecture Observations
- The frontend follows the existing EspoCRM Backbone.js view pattern.
- The backend uses PHP classes and dependency injection.
- Access control is checked before report data is returned.
- The ORM provides database query and entity-management functionality.
- No React dependency was found during the initial project inspection.

## 8. Testing Observation
An existing integration test pattern was inspected in:
tests/integration/Espo/Account/CreateTest.php

A dedicated SalesByMonth test was not found during the initial search.

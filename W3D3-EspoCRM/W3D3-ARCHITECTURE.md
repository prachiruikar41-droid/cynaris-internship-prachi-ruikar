# W3D3 - EspoCRM Architecture Analysis

## 1. Core Framework

**Path:** `application/Espo/Core/`

The Core directory contains the main framework components, including API, authentication, request handling and other shared services.

## 2. API Layer

**Path:** `application/Espo/Core/Api/`

RouteProcessor handles API request processing, authentication, controller/action resolution and response handling.

## 3. ORM Layer

**Path:** `application/Espo/ORM/`

EntityManager is the central access point for ORM operations. It coordinates entity creation, query building, query execution and database-related services.

## 4. CRM Module

**Path:** `application/Espo/Modules/Crm/`

The CRM module contains controllers, entities, hooks, jobs, resources and business tools.

## 5. Opportunity Sales Report

**Backend:** `application/Espo/Modules/Crm/Tools/Opportunity/Report/SalesByMonth.php`

**Controller:** `application/Espo/Modules/Crm/Controllers/Opportunity.php`

**Frontend:** `client/modules/crm/src/views/dashlets/sales-by-month.js`

**Metadata:** `application/Espo/Modules/Crm/Resources/metadata/dashlets/SalesByMonth.json`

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

`tests/integration/Espo/Account/CreateTest.php`

A dedicated SalesByMonth test was not found during the initial search.

## 9. W3D3 Feature Implementation

**Feature:** Current Month Filter in Sales by Month Dashlet

The Sales by Month dashlet originally provided Current Year, Current Quarter, Current Fiscal Year, Current Fiscal Quarter and Between date filter options.

The Current Month date range was already supported by the existing backend DateRange class. However, the option was missing from the SalesByMonth dashlet metadata.

**Implementation:**

- Added `currentMonth` to the `dateFilter` options in `SalesByMonth.json`.
- Reused the existing `DateRange::TYPE_CURRENT_MONTH` backend implementation.
- Reused the existing `Global.options.dateSearchRanges` translation, which already provides the Current Month label.
- The existing frontend passes the selected date filter to the report API.
- No additional backend or frontend code changes were required.

## 10. Feature Testing and Results

| Test | Expected Result | Status |
|---|---|---|
| JSON validation | Metadata JSON is valid | PASS |
| Metadata rebuild | EspoCRM rebuild completes successfully | PASS |
| Filter visibility | Current Month appears in Date Filter | PASS |
| Chart display | Chart displays after selecting Current Month | PASS |

**Test Evidence:**

`W3D3-EspoCRM Screenshots/W3D3-01-Current-Month-Filter.png`

**Result:** The Current Month option was successfully added and verified in the Sales by Month dashlet UI.


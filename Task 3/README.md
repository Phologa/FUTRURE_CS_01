# Task 3: API Security Risk Analysis

## Overview
This report presents an API Security Risk Analysis performed on 
JSONPlaceholder (https://jsonplaceholder.typicode.com), a public 
demo REST API.

## API Tested
- Name: JSONPlaceholder
- URL: https://jsonplaceholder.typicode.com
- Type: REST API
- Purpose: Testing and learning

## Tools Used
- Postman
- Browser
- Google Docs

## Key Findings

| Finding | Severity |
|---------|----------|
| No Authentication Required | MEDIUM |
| Excessive Data Exposure | MEDIUM |
| Rate Limiting Implemented | LOW (POSITIVE) |
| Security Headers Present | LOW (POSITIVE) |

## Remediation Recommendations
1. Implement authentication (OAuth 2.0 or JWT)
2. Apply Role-Based Access Control (RBAC)
3. Limit data exposure (Principle of Least Privilege)
4. Validate all user input
5. Conduct regular API security assessments

## Files
- API_Security_Risk_Analysis_Report.pdf
- /screenshots/

## Date
August 2026

## Author
Phologa Mojapelo
Future Interns Cyber Security Program

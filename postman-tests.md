# Postman Testing Guide

## Test 1 - Create Service

Method: POST

Endpoint:
/api/services

Example Body:

{
  "title": "Logo Design",
  "category": "Design",
  "description": "Professional logo service",
  "price": 5000,
  "provider_name": "Creative Studio"
}

Expected Result:
Status 201 Created

---

## Test 2 - Get All Services

Method: GET

Endpoint:
/api/services

Expected Result:
List of all services in JSON format.

---

## Test 3 - Get Service By ID

Method: GET

Endpoint:
/api/services/1

Expected Result:
One service object returned in JSON format.

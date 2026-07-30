# Salesforce Interview Readiness Bootcamp – Day 3 Assignment

## Project Title
Hospital OPD Management System

## Objective
The objective of this assignment is to understand Salesforce declarative automation using Validation Rules and Record-Triggered Flows, and to identify when to use Flow, Validation Rules, or Apex Triggers for different business requirements.

## Implemented Features

### 1. Record-Triggered Flow
- Created a Before-Save Record-Triggered Flow to automatically populate the Appointment Date when a new Appointment record is created.
- Created an After-Save Record-Triggered Flow to send an email notification after an Appointment is created.
- Created another After-Save Flow to automatically create a Prescription record when the Appointment Status changes to **Completed**.

### 2. Validation Rules
The following Validation Rules were implemented:
- Appointment Date cannot be blank.
- Patient must be selected.
- Doctor must be selected.

## Requirements Solved Using Flow
- Automatically populate Appointment Date.
- Send email notification after Appointment creation.
- Automatically create a Prescription record when Appointment Status becomes **Completed**.

## Requirements Solved Using Validation Rules
- Prevent saving an Appointment without an Appointment Date.
- Prevent saving an Appointment without selecting a Patient.
- Prevent saving an Appointment without selecting a Doctor.

## Requirements That Need Apex
For this assignment, all required automation was implemented using Salesforce declarative tools. Apex was not required. However, Apex is preferred for complex business logic, integrations with external systems, and advanced calculations.

## Why These Solutions Were Chosen
Record-Triggered Flows were selected because they provide an efficient low-code solution for automation such as field updates, email notifications, and related record creation. Validation Rules were used to ensure data quality by preventing invalid records from being saved. Apex was not used because the project requirements could be completed using declarative automation.

## Tools Used
- Salesforce Trailhead Playground
- Salesforce Flow Builder
- Validation Rules
- Lightning Experience
- Visual Studio Code
- Salesforce CLI

## Outcome
The Hospital OPD Management System was successfully enhanced using Salesforce declarative automation. All required flows and validation rules were created, tested, and verified successfully. This assignment improved my understanding of Salesforce automation tools and strengthened my ability to choose the appropriate solution for different business requirements.

---
**Developed By:** Priyanka Satya Sri Muthyala  
**Roll Number:** 23PA1A05G3

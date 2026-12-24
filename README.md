# StreamPulse -- OTT Content Licensing & Royalty Engine

StreamPulse is a Salesforce-based project designed to manage OTT content
licensing, territory coverage, viewership records, royalty calculations,
and business reporting in one application.

> **Project status:** Core implementation and documentation are
> available. Some end-to-end checks remain pending. See [Testing
> Status](#testing-status-and-known-limitations).

## Project Overview

OTT platforms manage content from multiple studios, titles, territories,
and licence agreements. Manual tracking of licence periods, viewership,
and royalty terms can cause errors, delayed statements, and limited
business visibility.

StreamPulse centralises these workflows on Salesforce.

### Main Objectives

-   Maintain studio and content-title information.
-   Manage licence agreements, approval status, validity dates, and
    royalty terms.
-   Map licence agreements to permitted territories.
-   Record and validate viewership.
-   Configure royalty tiers using Custom Metadata.
-   Calculate royalties and generate monthly statements and line items
    using Apex.
-   Display statement information through a Lightning Web Component.
-   Provide operational reports and dashboards.

## Technology Stack

  Technology                     Usage
  ------------------------------ -----------------------------------------
  Salesforce Developer Edition   Cloud platform and application
  Custom Objects and Fields      Store business records
  Lookup / Master-Detail         Connect related records
  Validation Rules               Enforce licence and View Log data rules
  Approval Process               Review Licence Agreements
  Custom Metadata Types          Store configurable royalty tiers
  Apex                           Royalty calculation logic
  Batch Apex                     Process View Logs in batches
  Scheduled Apex                 Scheduled batch execution
  Lightning Web Components       Royalty statement interface
  Reports and Dashboards         Business analytics

## Data Model

  -----------------------------------------------------------------------
  Custom Object                       Purpose
  ----------------------------------- -----------------------------------
  `Studio__c`                         Production studio information

  `Content_Title__c`                  Movies, series, and other OTT
                                      titles

  `Licence_Agreement__c`              Licence dates, approval status, and
                                      royalty terms

  `Territory__c`                      Permitted countries or regions

  `Licence_Territory__c`              Junction object mapping licences to
                                      territories

  `View_Log__c`                       View counts, watch minutes, and
                                      processing status

  `Royalty_Statement__c`              Monthly royalty summary

  `Royalty_Line__c`                   Royalty details by content and
                                      territory
  -----------------------------------------------------------------------

### Key Relationships

-   Studio → Content Title: Lookup
-   Content Title → Licence Agreement: Master-Detail
-   Licence Agreement → Licence Territory: Master-Detail
-   Territory → Licence Territory: Master-Detail
-   Content Title, Licence Agreement, and Territory → View Log: Lookup
    relationships
-   Royalty Statement → Royalty Line: Master-Detail

`Licence_Territory__c` supports many-to-many mapping between licence
agreements and territories.

## Application Workflow

1.  Create a Studio record.
2.  Add the Studio's Content Title records.
3.  Create a Licence Agreement with validity dates and royalty terms.
4.  Submit the licence for approval and maintain its permitted
    territories.
5.  Create View Log records for the relevant content, licence,
    territory, and date.
6.  Validation rules prevent invalid View Log data.
7.  The royalty calculation service selects the applicable configured
    tier.
8.  Batch Apex processes eligible View Logs and creates or updates
    Royalty Statements and Royalty Lines.
9.  The Lightning interface, reports, and dashboard provide access to
    the resulting information.

## Royalty Tier Configuration

Royalty tiers are stored in the `Royalty_Tier__mdt` Custom Metadata
Type.

The documented example configuration is:

  View Range              Example Royalty Rate
  --------------------- ----------------------
  0--100,000                                2%
  100,001--1,000,000                        3%
  1,000,001 and above                       5%

These are documented example tiers. The final financial calculation also
depends on the agreed royalty base, territory rate, and
minimum-guarantee rules.

## View Log Validation

Two documented validation rules are used:

### `Validate_Positive_View_Count`

-   Rejects View Logs when `View_Count__c` is zero or negative.
-   Error: **View Count must be greater than zero.**

### `Validate_View_Log_Licence_Period`

-   Requires the related Licence Agreement to have Active status.
-   Requires View Date to fall between the licence Start Date and End
    Date.
-   Error: **View Log can only be created for an Active licence and
    within its licence period.**

The Task 1.5 documentation records three sample View Logs for **The
Space Journey** in **India**, with 1,000, 2,000, and 3,000 views.

## Apex Components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  `RoyaltyCalculationService`         Selects a royalty tier, calculates
                                      royalty amounts, and applies
                                      minimum-guarantee logic

  `MonthlyRoyaltyBatch`               Processes eligible View Logs and
                                      creates or updates statements and
                                      lines

  `MonthlyRoyaltyScheduler`           Scheduled Apex entry point for
                                      monthly batch processing

  `RoyaltyCalculationServiceTest`     Tests calculation and
                                      tier-selection scenarios

  `MonthlyRoyaltyBatchTest`           Tests batch processing and
                                      record-handling scenarios

  `MonthlyRoyaltySchedulerTest`       Tests scheduler registration and
                                      cron details
  -----------------------------------------------------------------------

## User Interface and Analytics

The project documentation describes:

-   **StreamPulse Lightning App** for central navigation.
-   **Royalty Statement Viewer LWC** for reviewing royalty statement
    information.
-   **Operational reports** for territories, content titles, View Logs,
    studios, and Licence Agreements.
-   **StreamPulse Business Analytics** dashboard with report-based
    components for studio, content, View Log, licence, and view-count
    information.

Check live LWC totals, scheduled execution, and dashboard values against
current Salesforce records before presenting them as verified.

## Repository Structure

The repository contains task-wise documentation and supporting folders,
including:

-   Batch Apex Royalty Processor
-   Custom Metadata Configuration
-   Royalty Dashboard / Reports and Dashboards
-   StreamPulse Lightning App
-   `StreamPulse_Final_Documentation.docx`

Use the repository folders for detailed task documentation,
configuration references, and implementation notes.

## Testing Status and Known Limitations

Testing evidence is documented, but not every acceptance test is
confirmed as passed.

-   View Log positive-count and licence-period validation rules are
    documented with test evidence.
-   The project report records **97%** coverage for
    `RoyaltyCalculationService`.
-   The updated project report records **89%** coverage for
    `MonthlyRoyaltyBatch`; an earlier Salesforce source snapshot
    recorded 0%. Current coverage should be reconfirmed.
-   A previous `MonthlyRoyaltyBatchTest` run recorded **8 passed and 1
    failed**. The failing method was
    `testPartialInvalidLogsPreserveInvalidOnlyGroupLine`; a successful
    rerun is not confirmed.
-   The scheduler unit test is documented, but successful live Scheduled
    Apex execution is not confirmed. A previous job observation showed
    an Aborted status.
-   The Salesforce source reference recorded Licence Expiry Automation
    as an inactive Flow. Do not assume expiry reminders are operational.
-   Previously observed LWC summary values were inconsistent and require
    reconciliation against Royalty Statement and Royalty Line records.
-   A successful 10,000+ View Log bulk test and separate role-based
    access tests are not evidenced in the supplied documentation.

Before considering the project fully verified, rerun the Apex test
classes, confirm current code coverage, verify the live scheduler,
reconcile LWC and dashboard totals, and complete the planned bulk and
access tests.

## Team

  Role          Name
  ------------- -------------------------------
  Team Leader   Chennuru Thulasiram Reddy
  Member        Kari Hanumanthappa Gari Veena
  Member        Marasu Prasanna
  Member        Avula Vyomasri
  Member        Jana Tharun

## Repository Purpose

This repository contains StreamPulse Salesforce project documentation
and task-wise implementation references. It supports project review,
testing, demonstration, and future development.

------------------------------------------------------------------------

**Project:** StreamPulse -- OTT Content Licensing & Royalty Engine\
**Platform:** Salesforce Developer Edition\
**Domain:** Entertainment and Media

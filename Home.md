# Welcome to our wiki page!

# Table of Contents
- [0 Overview](#0-overview)
- [1 Problem Statement](#1-problem-statement)
- [2 Design Decisions](#2-design-decisions)
  - [2.1 Logical Data Model](#21-logical-data-model)
    - [2.1.1 Asset Table](#211-asset-table)
    - [2.1.2 Order](#2.1.2-order)
    - [2.1.3 EOL](#213-eol)
    - [2.1.4 EOLLineItem](#214-eollineitem)
    - [2.1.5 Valid Value Types](#215-valid-value-types)
    - [2.1.6  EOLORDERS](#216-eol)
- [3.1 System Interface Requirements](#31-system-interface-requirements)
- [3.2 System Interfaces](#32-system-interfaces)
- [3.3 System Functions & EOL Status](#33-system-functions--eol-status)
- [3.4 Interface with Hermes (ABSPL on ServiceNow)](#34-interface-with-hermes-abspl-on-servicenow)	

## 0-Overview

The High Level Design (HLD) describes how an application will implement the architectural concept and meet the requirements allocated to that application. The High Level Design describes the functionality the application will provide, the overall design for providing that functionality and meeting the nonfunctional requirements, and the rationale for choosing that design. The High Level Design also describes how the application will cooperate and interface with other applications to provide an integrated solution that achieves the architectural concept. 

The High Level Design covers these topics: 
Problem Statement 
Design Decisions 
Alternative Designs 
Assumptions/Risks 
Other Plans/References

## 1-Problem Statement

This project is to integrate the NC3 procurement and logistics (forward and reverse) functionality with 
Hermes (ABSPL).   ABS Procurement and Logistics (ABSPL) is an ATTCOMM instance of ServiceNow.  
New interfaces will be developed to support equipment procurement and logistics functions with ABSPL 
system.  

## 2-Design Decisions 

Project 414427/424779 will develop new interfaces between NC3 and ABSPL to collaborate the procurement and logistics functions for managed services CPE orders.  Bulk equipment ordering and inventory management functionality will also be moved to ABSPL.   

Services in scope are AVPN Managed, EVPNS, ADIG, Applications Management (phase 1) and ADI 
(phase 3) services. 

## 2.1-Logical Data Model

To support interface change with Hermes and enhanced EOL data, this project will need changes to database schema with new fields / data elements in existing tables.

## 2.1.1-Asset Table
Modify the following column in the ASSET table:

| Column Name | Data Type | Length | Nullable | Default | Foreign Key |
|-------------|-----------|--------|----------|---------|-------------|
| LINE_SYS_ID | VARCHAR2  | 32     | Y        | -       | -           |



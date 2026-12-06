# Marine Fuel Compliance & Inspector Dispatch Tracker

## Project Overview
This repository demonstrates a structured operational tracking and data auditing workflow designed for **marine fuel compliance monitoring, vessel inspection documentation, and inspector dispatch coordination**. 

The project simulates daily operational tasks including data entry verification, discrepancy detection (e.g., sulfur content limits under IMO regulations, missing Bunker Delivery Notes), and personnel scheduling across port terminals.

## Key Operational Capabilities Demonstrated
* **Data Entry & Quality Assurance:** Standardizing vessel inspection logs and auditing numerical fuel metrics for accuracy and completeness.
* **Compliance Auditing:** Flagging non-compliant fuel batches (e.g., Sulfur % > 0.50% VLSFO limit) and missing regulatory documentation.
* **Dispatch & Scheduling Coordination:** Managing inspector assignments, shift timings, and port terminal logistics without scheduling conflicts.
* **Operational Reporting:** Summarizing daily inspection statuses (`Completed`, `Action Required`, `Scheduled`) for management review.

## Repository Structure
* `vessel_fuel_compliance_log.csv`: Master dataset tracking vessel IMO numbers, bunker fuel quantities, sulfur compliance checks, BDN (Bunker Delivery Note) verification, and audit remarks.
* `inspector_dispatch_schedule.csv`: Daily dispatch log coordinating inspection personnel, assigned vessels, port berths, and operational status.

## Tools & Formats
* Microsoft Excel / CSV Data Structuring
* Data Validation & Anomaly Detection
* Operational Documentation & Record Keeping

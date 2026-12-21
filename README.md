# PROFIBUS Predictive Maintenance

Open tools and study material for predictive maintenance of industrial networks, focused on **PROFIBUS**, **Fieldbus** and **industrial Ethernet** used in mining and process plant automation.

This project explores how diagnostic data from legacy industrial networks can be combined with simple anomaly detection and AI-assisted analysis to identify early signs of communication degradation before a failure stops production.

## Why this project exists

In the operation that motivated this work, communication failures in industrial networks were associated with **321 hours of downtime in one year**, including **221 stops linked to PROFIBUS**.

Most diagnostic tools for these networks are proprietary, expensive and closed. Open, documented examples that combine field diagnostic data, anomaly scoring and practical troubleshooting guidance are rare, especially for automation technicians and engineers working with legacy networks in Brazil.

This repository aims to fill that gap with reusable, open material that can be studied, tested with simulated data and adapted to real diagnostic workflows.

## Goals

- Detect early signs of degradation in PROFIBUS, Fieldbus and industrial Ethernet networks
- Turn diagnostic counters and field observations into a simple, explainable anomaly score
- Prioritize field inspections based on risk, not only on failures that already happened
- Document practical troubleshooting steps for common communication problems
- Share reusable agent skills and Python examples for industrial network diagnostics

## What is included

- **Diagnostic concepts** for PROFIBUS, Fieldbus and industrial Ethernet degradation
- **Anomaly scoring approach** based on a reference window, gradual degradation trends and deviation from normal behavior
- **Python simulator ideas** for generating synthetic diagnostic data over time, including gradual degradation in the final days of a 30-day window
- **Agent skill material** (`profibus-diagnostico`) for structured diagnostic analysis, with a suggested next field test for each finding
- **Study notes** connecting industrial automation practice with AI-assisted predictive maintenance

## Example diagnostic workflow

1. Collect diagnostic data from the network over a reference period
2. Establish a baseline for normal communication behavior
3. Monitor counters and events for gradual degradation
4. Calculate an anomaly score for each segment or device
5. Rank the highest-risk segments for field inspection
6. Record the field finding and feed it back into the analysis

## Intended users

- Industrial automation technicians and engineers
- Maintenance teams working with PROFIBUS and Fieldbus networks
- Students and researchers in industrial automation and applied AI
- Mining and process plant teams dealing with legacy network reliability

## Project status

Early stage. The project is under active development as part of an applied AI specialization pre-project on predictive maintenance for industrial automation systems.

Contributions, corrections and field experience reports are welcome, especially from professionals who work with PROFIBUS, Fieldbus, ABB System 800xA, AC 800M controllers and industrial Ethernet in real plants.

## Safety and data note

This repository contains only open study material and simulated or generic examples. It does not contain proprietary plant data, network addresses, credentials, equipment tags or internal company documents.

Always validate any diagnostic conclusion in the field and follow your plant's safety, change management and lockout procedures before intervening in an industrial network.

## License

MIT

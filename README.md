# Ice Cream Shop Simulation using Simul8

## Overview

This project models and analyzes the operation of an ice cream shop (**L'Gelato**) using **discrete-event simulation** in Simul8.

The goal is to evaluate system performance, identify inefficiencies, and propose improved configurations of resources and service structure.

---

## Implementation

The simulation models the full customer flow, from arrival and ordering to service, consumption, and payment.

* **System Modeling**
  Defines entities (customers), resources (staff, tables), and activities (ordering, preparation, serving).
  The system logic is represented through an activity cycle diagram describing interactions between customers and resources. 

* **Simulation Logic**
  Includes:

  * probabilistic product choices
  * multiple service stations (ice cream, coffee, waffles, etc.)
  * queueing and priority rules
  * dine-in vs take-away decisions
  * customer abandonment after waiting

---

## Execution (Simul8)

The model is implemented and executed in **Simul8** with the following setup:

* Simulation horizon: **2 weeks**
* Warm-up period: **60 minutes**
* Multiple replications (100+ runs depending on KPI)
* Performance measured using:

  * average waiting times
  * resource utilization
  * customer time in system

Replications are determined using the Trial Calculator to ensure statistical accuracy.

---

## Scenarios

* **Initial Scenario**
  Full-service system with multiple specialized roles.
  Results show low waiting times but low resource utilization.

* **Scenario 1**
  Combines underutilized roles into one resource.
  Improves utilization without affecting performance.

* **Scenario 2**
  Self-service model with fewer staff and reduced capacity.
  Increases efficiency with slight increases in waiting times and small customer abandonment.

---

## Results

* Initial system: efficient but underutilized
* Scenario 1: best balance between efficiency and service quality
* Scenario 2: highest efficiency with acceptable trade-offs

---

## Conclusion

The simulation highlights the trade-off between **resource efficiency** and **customer experience**.

* Scenario 1 is preferred for maintaining service quality
* Scenario 2 is suitable for cost reduction and simplified operation

---

## Author

Panagiota Machaira, Student ID: 3210119

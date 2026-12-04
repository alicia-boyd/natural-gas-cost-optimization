# Natural Gas Supply Optimization & Environmental Compliance

**Natural State Gas Co. | MBA Business Analytics Project | December 2026**

## Executive Summary

This project applies linear programming, Excel Solver, and scenario analysis to optimize natural gas supply decisions for a hypothetical regional energy company.

The analysis evaluates the financial and operational trade-offs associated with stricter environmental regulations while maintaining customer demand and production capacity requirements.

### Key Results

- 40% reduction in daily methane emissions
- 8.67% increase in minimum daily operating costs
- 100% of customer demand satisfied
- $929,736.11 in estimated additional annual operating costs under stricter regulations

## Business Problem

Natural State Gas Co. must determine the most cost-effective combination of natural gas supply methods while balancing operating expenses, customer demand, production capacity, and environmental compliance.

## Tools & Techniques

- Microsoft Excel
- Excel Solver (Simplex LP)
- Linear Programming
- Mathematical Optimization
- Scenario Analysis
- Financial Impact Analysis
- Data Visualization
- Business Decision Modeling

## Model Inputs

| Supply Method | Cost per Mcf | Emissions (lbs/Mcf) | Daily Capacity (Mcf) |
| --- | ---: | ---: | ---: |
| Conventional Production | $2.50 | 0.50 | 6,000 |
| Emission-Controlled Production | $3.20 | 0.10 | 7,000 |
| External Supplier | $3.80 | 0.05 | 3,000 |

## Optimization Methodology

### Decision Variables

- X1 = Conventional production
- X2 = Emission-controlled production
- X3 = External supplier

### Objective Function

Minimize total daily supply cost:

**Z = 2.50X1 + 3.20X2 + 3.80X3**

### Model Constraints

- Daily customer demand of 10,000 Mcf
- Maximum allowable methane emissions
- Individual supply capacity limitations
- Nonnegative decision variables

Excel Solver's Simplex LP method was used to determine the optimal supply allocation under two environmental scenarios.

## Scenario Analysis & Results

| Performance Metric | Baseline | Stricter Regulations |
| --- | ---: | ---: |
| Daily Operating Cost | $29,375.00 | $31,922.22 |
| Daily Methane Emissions | 2,500 lbs | 1,500 lbs |
| Customer Demand Satisfied | 100% | 100% |

### Financial Impact

- Additional daily operating cost: $2,547.22
- Estimated additional annual cost: $929,736.11
- Operating cost increase: 8.67%
- Methane emissions reduction: 40%

## Key Business Insights

- Selecting the least expensive supply method alone does not necessarily produce a feasible solution.
- Environmental constraints influence optimal supply decisions.
- Emission-controlled production reaches maximum capacity under stricter regulations.
- Capacity limitations increase reliance on more expensive external suppliers.
- Scenario analysis supports proactive financial and operational planning.

## Managerial Recommendations

1. Evaluate the feasibility of expanding emission-controlled production capacity.
2. Review external supplier agreements for potential cost-saving opportunities.
3. Incorporate scenario analysis into strategic and operational planning.
4. Conduct additional financial analysis before making capital investment decisions.

## Assumptions & Limitations

- The company and numerical inputs are hypothetical.
- Customer demand remains constant.
- Supply costs and emissions rates remain fixed.
- Seasonal demand fluctuations are excluded.
- Capital investment expenses are excluded.
- Annual cost estimates assume consistent operating conditions over 365 days.

## Project Deliverables

- [Excel Optimization Model](Natural_Gas_Optimization_Model.xlsx)
- [Project Presentation (PDF)](Natural_Gas_Optimization_Presentation%28pdf%29.pdf)


## Skills Demonstrated

Business Analytics | Financial Analysis | Operations Research | Mathematical Modeling | Data Visualization | Strategic Decision-Making | Environmental Compliance Analysis

## Author

**Alicia Boyd**

MBA Student – Business Analytics  
University of Arkansas at Little Rock

[Connect on LinkedIn](https://www.linkedin.com/in/alicia-boyd)

---

*This project was developed for academic and professional portfolio purposes using a hypothetical business scenario.*

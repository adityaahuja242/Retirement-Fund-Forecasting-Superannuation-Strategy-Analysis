# Retirement Fund Forecasting & Superannuation Strategy Analysis

## Project Overview

This project develops a retirement forecasting and investment strategy analysis for a 30-year-old professional planning for retirement at age 65.

The objective is to evaluate whether the current superannuation contribution and investment allocation strategy is sufficient to meet long-term retirement goals, while balancing growth, risk, inflation, tax implications, and portfolio volatility.

The project applies financial modelling, Monte Carlo simulation, scenario analysis, and retirement planning logic to compare different superannuation strategies and recommend a more suitable long-term investment approach.

---

## Business Problem

The client wants to retire at age 65 with enough accumulated funds to maintain a comfortable lifestyle, cover weekly living expenses, travel, leisure activities, healthcare costs, and unexpected financial needs.

The key business question is:

**Will the current superannuation strategy generate enough retirement wealth, or should the investment allocation and contribution strategy be adjusted?**

The analysis compares the current conservative allocation against a proposed growth-oriented hybrid strategy.

---

## Client Profile

- Age: 30
- Retirement age: 65
- Investment horizon: 35 years
- Current annual salary: NZD 80,000
- Expected salary growth: 3.5% annually
- Salary growth volatility: ±0.7%
- Employer contribution match: 3%
- Initial personal contribution: 6%
- Increased personal contribution after age 40: 15%
- Retirement target: approximately NZD 2.1 million

---

## Current Investment Allocation

The current superannuation portfolio is allocated across three funds:

| Fund | Allocation | Expected Return | Volatility |
|---|---:|---:|---:|
| Stable Bonds Fund | 40% | 3.5% | 4.0% |
| Balanced Hybrid Fund | 40% | 6.5% | 8.5% |
| SkyHigh Equity Growth Fund | 20% | 10.5% | 20.5% |

The current allocation provides stability but limits long-term growth potential.

---

## Proposed Strategy

The project recommends a **20:15 Hybrid Strategy**, designed to increase growth exposure during the early investment period and gradually reduce risk closer to retirement.

### Phase 1: High-Growth Phase
**Years 1–20**

- 10% Stable Bonds
- 20% Balanced Hybrid
- 70% SkyHigh Equity

This phase maximises long-term growth while the investor has time to absorb market volatility.

### Phase 2: Hybrid Transition Phase
**Years 21–25**

- Gradual annual reduction in SkyHigh Equity exposure
- Funds reallocated into Stable Bonds and Balanced Hybrid Fund

This phase reduces risk as retirement approaches.

### Phase 3: Balanced Allocation Phase
**Years 26–35**

- 30% Stable Bonds
- 40% Balanced Hybrid
- 30% SkyHigh Equity

This phase focuses on preserving accumulated wealth while maintaining moderate growth.

---

## Methodology

The project used a financial forecasting model incorporating:

- Salary growth assumptions
- Employer contribution matching
- Personal contribution increases
- Portfolio return assumptions
- Fund volatility
- Inflation adjustment
- Tax considerations
- Monte Carlo simulation
- Best-case, average-case, and worst-case scenarios

Monte Carlo simulation was used to model uncertainty in salary growth and market performance across 1,000 iterations.

---

## Key Analytical Techniques

- Retirement forecasting
- Portfolio allocation analysis
- Risk-return evaluation
- Monte Carlo simulation
- Scenario analysis
- Inflation-adjusted financial modelling
- Long-term contribution modelling
- Tax-adjusted fund projection
- Retirement withdrawal planning

---

## Key Results

The analysis found that the current conservative strategy was unlikely to meet the retirement target.

### Default Strategy

- Average projected balance: approximately NZD 917,677
- Maximum projected balance: approximately NZD 1,878,790
- Minimum projected balance: approximately NZD 461,549
- Probability of reaching NZD 2 million: 0%

### Hybrid Strategy

- Average projected balance: approximately NZD 2,084,559
- Maximum projected balance: approximately NZD 7,356,023
- Minimum projected balance: approximately NZD 823,996
- Probability of reaching NZD 2 million: approximately 48%

The Hybrid Strategy significantly improves the probability of achieving the retirement target while maintaining a structured risk-reduction approach closer to retirement.

---

## Business Recommendations

Based on the analysis, the recommended strategy is to adopt the **20:15 Hybrid Strategy**.

Key recommendations include:

- Increase personal contributions to 15% after age 40
- Use a higher-growth allocation during the early investment years
- Gradually reduce equity exposure between ages 50 and 55
- Move into a more balanced allocation closer to retirement
- Review the portfolio regularly to adjust for market conditions
- Maintain an emergency buffer for unexpected expenses
- Use structured withdrawals after retirement to preserve long-term fund sustainability

---

## Tools Used

- Microsoft Excel
- Monte Carlo Simulation
- Financial Modelling
- Scenario Analysis
- Retirement Forecasting
- Portfolio Risk Analysis

---

## Repository Structure

```bash
├── data/
│   ├── sample_inputs.xlsx
│
├── models/
│   ├── retirement_forecasting_model.xlsx
│
├── reports/
│   ├── final_retirement_strategy_report.pdf
│
├── visuals/
│   ├── simulation_outputs.png
│   ├── strategy_comparison.png
│
├── README.md

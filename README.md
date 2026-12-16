# Simulation-Marginal costing
make or buy decision
# Make or Buy Decision Simulator

## 1. Project Overview

The Make or Buy Decision Simulator is an interactive cost accounting tool designed to help users evaluate whether a business should manufacture a component internally (Make) or purchase it from an external supplier (Buy).

The application applies **Marginal Costing, Break-Even Analysis, Sensitivity Analysis and Monte Carlo Simulation** to evaluate alternative decisions under conditions of uncertainty.

It performs 5,000 random simulation trials and presents the results through interactive visualisations and financial indicators.

## 2. Objectives

- Understand the financial implications of make-or-buy decisions.
- Apply marginal costing concepts to business decisions.
- Identify the impact of fixed and variable costs.
- Calculate the breakeven production volume.
- Examine the effect of demand and cost uncertainty.
- Understand how supplier disruption risk affects sourcing decisions.
- Develop data-driven managerial decision-making skills.

## 3. Technologies Used

- HTML5 – Application structure.
- CSS3 – Styling and responsive layout.
- JavaScript – Cost calculations and simulation logic.
- SVG – Interactive data visualisations.
- Google Fonts – Public Sans typography.

## 4. System Requirements

- Windows, macOS or Linux.
- Google Chrome, Microsoft Edge, Firefox or Safari.
- Internet connection for loading Google Fonts (optional).

No additional software installation or package dependencies are required.

## 5. Installation and Execution

### Step 1: Download the Project

Download or clone the project repository to your computer.

### Step 2: Locate the HTML File

Locate the main application file.

**File name:** `index.html`

### Step 3: Run the Application

Double-click `index.html` or right-click and select Open With → Google Chrome / Microsoft Edge.

The simulator will open directly in your browser.

No server or command-line execution is required.

## 6. Input Parameters

The simulator allows users to modify the following parameters:

### Volume and Costs
- Expected annual demand.
- Direct material cost per unit.
- Direct labour cost per unit.
- Variable overhead per unit.
- Supplier purchase price per unit.
- Avoidable fixed cost of manufacturing.
- Additional purchasing costs.
- Capacity opportunity cost.

### Risk
- Supplier disruption probability.
- Cost associated with supplier disruption.

### Uncertainty
- Demand uncertainty.
- Production cost uncertainty.
- Supplier price uncertainty.

## 7. Analytical Methods

The application incorporates the following methods:

1. **Marginal Costing:** Compares relevant manufacturing and purchasing costs.
2. **Break-Even Analysis:** Identifies the volume at which the total cost of making equals the total cost of buying.
3. **Monte Carlo Simulation:** Conducts 5,000 random trials to examine possible cost outcomes.
4. **Sensitivity Analysis:** Examines the relationship between individual input variables and potential savings.
5. **Risk Analysis:** Incorporates supplier disruption probability and associated financial consequences.

## 8. Output and Visualisations

The simulator generates the following outputs:

- Decision recommendation: MAKE, BUY or TOSS-UP.
- Probability that manufacturing is cheaper.
- Average expected savings from manufacturing.
- Average cost of manufacturing.
- Average cost of purchasing.
- Breakeven production volume.
- Most likely case savings.
- Distribution of savings across simulation trials.
- Cost comparison by production volume.
- Sensitivity analysis of decision drivers.

## 9. How to Use the Simulator

1. Open the application in a web browser.
2. Review the default input assumptions.
3. Adjust the sliders to reflect the business situation.
4. Observe how the decision recommendation changes.
5. Examine the probability of making being cheaper.
6. Review the savings distribution and breakeven analysis.
7. Identify the variables that influence the decision most significantly.
8. Click **Draw New Random Trials** to generate a new simulation sample.

## 10. Important Assumptions and Limitations

- The default numerical values are illustrative assumptions and not actual company data.
- The application uses triangular distributions to model uncertainty.
- The simulation uses 5,000 trials.
- Supplier disruption is represented as a binary risk event.
- The model assumes the specified cost relationships remain applicable throughout the analysis.
- Results are dependent on the quality and relevance of user-entered assumptions.
- The simulation is intended for educational and managerial decision-support purposes and should not be treated as a substitute for a comprehensive operational feasibility study.

## 11. Intended Users

- MBA and management students.
- Cost and Management Accounting faculty.
- Finance and operations managers.
- Business decision-makers.
- Students learning managerial decision-making and quantitative analysis.

## 12. Project Structure

```text
Make-or-Buy-Simulator/
│
├── index.html
└── README.md
```

## 13. License and Usage

This project may be used for academic demonstrations, classroom activities, managerial learning and educational experimentation. Any redistribution should acknowledge the original project creator.

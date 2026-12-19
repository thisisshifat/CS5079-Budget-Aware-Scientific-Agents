# Evaluating Budget-Aware Scientific AI Agents: Performance, Cost, and Failure Analysis

## Overview

This project analyzes different approaches and cost constraints for AI agents.
Specifically, we look into what the best approach is to determine when to verify an answer for validity, accuracy, and reliability of the response given to scientific questions within a given cost constraint.

Three agent strategies are compared:

- **Basic Agent:** A baseline strategy that attempts to answer tasks without explicit budget-aware planning.
- **Budget-Aware Agent:** An approach aimed at taking into account resource limitations when executing tasks.
- **Verification Agent:** An approach that involves verifying answers prior to delivery.

Trade-offs of quality, time and compliance to budget are analyzed for each approach.

## Research Objectives

The main objectives of this project are:

1. Comparing performance of various AI agent strategies on scientific question answering tasks.
2. Evaluating estimated answer generation cost in relation to answer quality.
3. Studying the impact of verification on agent performance.
4. Identifying the nature of agent failure including bad answers, slow answers, etc.
5. Determining potential advantages and disadvantages of budget aware agents.

## Research Questions

This project addresses the following research questions:

- **RQ1**: What is the performance difference between budget aware agents and baseline agents?
- **RQ2**: Is there a conflict among answer quality, estimate of answering cost and execution speed with different agents?
- **RQ3**: What is the impact of checking/verification on quality of answers and efficiency of agents?
- **RQ4**: What failure types occurred with each agent?



## Methodology

We designed a framework to compare several agent strategies on question answering tasks on different domains of science.

The agent’s performance is assessed using the following metrics:

| Metric | Description |
|---|---|
| Answer Quality | Value assigned to answer based on user preference |
| Estimated Cost | Expected monetary cost to answer question |
| Response Time | Time taken by the agent to answer the question |
| Budget Compliance | Whether agent was answer generated within the budget |
| Failure Rate | Ratio of tasks which failed to generate the answer |
| Low Quality Answer Rate | Ratio of tasks which failed to generate an adequate answer |
| Answer Quality vs. Estimated Cost | Answer Quality vs. Estimated Cost |


Python, Pandas, NumPy and Matplotlib are used to analyze data and create the plots.

## Experimental Analysis

This project includes the following analyses:

- Performance differences among different agent models.
- Comparison of answer quality to cost.
- Average response time of agents.
- Level of budget constraint violations.
- Failure rate analysis.
- Detailed results comparisons.
- Plots demonstrating outcomes of experiments.

Plots and comparisons created in this analysis are saved in the project repository.


## Repository Structure


CS5079-Budget-Aware-Scientific-Agents/
│
├── data/
│   └── Experimental task data
│
├── figures/
│   └── Generated research figures
│
├── logs/
│   └── Experiment logs
│
├── results/
│   ├── all_experiment_results.csv
│   ├── agent_summary.csv
│   ├── final_performance_comparison.csv
│   ├── quality_cost_tradeoff.csv
│   └── Failure analysis outputs
│
├── research_submission/
│   └── Research submission materials
│
├── CS5079_Budget_Aware_Agents.ipynb
│
└── README.md



## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## Running the Project

The project is hosted on Google Colab.

1. Open the research notebook.
2. Install any Python libraries if required.
3. Execute the code blocks in the research notebook.
4. Check the results.
5. View the outputs including plots and summaries in CSV files, stored in outputs folder.


## Limitations

This evaluation is constrained by the nature of the tasks we tested, the methods we used to construct the agents, the scoring system we adopted, and the resources available to us.
Our costing is also relative to the experiment and the model used.
As such our results are bound to this context. Results on performance of various configurations of agents to query different scientific domains may differ.


## Academic Context

This project is part of the **CS5079 Evaluation of AI Systems** research project, at the University of Aberdeen.
The evaluation covers aspects such as resource constraints, costs and failure modes of AI agents.

## Author

**SHIFAT AHAMED**
**BAKARE IDOWU**
**ASMINA PARVEEN**

## License

This repository is intended for academic and research purposes.

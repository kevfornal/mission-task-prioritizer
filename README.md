🎯 Engineering Task Triage (OpEx Initiative)

A Decision-Support Web Application for Defense System Modernization

📌 Executive Summary & Program Context

In large-scale defense modernization programs (such as phased-array radar sub-system upgrades), engineering teams are inundated with concurrent tasks: hardware obsolescence mitigation, Engineering Change Proposals (ECPs), software patching, and thermal/power (SWAP-C) analysis.

As part of an Operational Excellence (OpEx) and Lean engineering initiative, I built this application to eliminate subjective triage. This tool provides a deterministic, mathematically sound prioritization framework to align engineering resources with mission-critical path deliverables.

🚨 The Problem

Radar modernization programs face strict schedule constraints and Earned Value Management (EVM) targets. When the engineering backlog grows, program managers often struggle to objectively prioritize work due to information silos.

-The Pain: Highly-paid Systems Engineers waste hours in weekly Control Board meetings manually debating what to fix next.

-The Impact: Slower cycle times, delayed integration testing, and schedule slip on critical radar upgrades.

-The Solution: A lightweight, automated triage application that intakes engineering tasks, scores them against a standardized programmatic rubric, and outputs an objective priority queue.

🧮 How It Works: The Scoring Algorithm

The app computes a priority score using a calibrated deterministic formula adapted from ICE/RICE methodologies, specifically tailored for defense engineering:

$$Score = \frac{Urgency + Impact + Risk}{Effort}$$

-Urgency (1-5): How soon does the Fleet or testing facility need this? (e.g., 5 = Blocks imminent live-fire test).

-Impact (1-5): Does this resolve a critical system failure or improve radar sensitivity/range?

-Risk (1-5): What is the programmatic/safety risk of not doing this task? (e.g., 5 = Potential loss of mission capability).

-Effort (1-5): How many engineering hours/sprints will this consume?

Why divide by Effort? (Return on Engineering Effort)
In OpEx, resource capacity is our heaviest constraint. By putting Effort in the denominator, the algorithm mathematically bubbles "Quick Wins" (high-impact, low-effort tasks) to the top of the queue. This prevents teams from getting bogged down in massive, low-impact tasks while critical, easy-to-fix bugs sit in the backlog.

⚖️ Trade-offs & Architecture Decisions

As a TPM, I evaluated multiple approaches before defining the MVP architecture:

Deterministic Formula vs. Machine Learning / AI: I deliberately chose a linear mathematical model over an AI/ML algorithm. In the DoD and defense contracting environment, explainability is a strict requirement. If an auditor or military customer asks why a specific thermal management ECP was prioritized over a software UI update, we must provide a transparent, traceable metric. AI black-box models introduce unacceptable programmatic risk for version 1.0.

Standardized Rubric vs. Arbitrary Scoring: To prevent "score inflation" (where engineers mark all their own tasks as a '5'), the 1-5 scale requires a mapped rubric (e.g., an Effort of 5 equals >100 hours of labor).

Ruby on Rails vs. Microservices: Selected Rails with SQLite for a monolithic MVP. It provides the fastest "Time-to-Value" for an internal OpEx tool, allowing rapid prototyping without the overhead of maintaining Kubernetes clusters or complex CI/CD pipelines for a purely internal administrative tool.

🚀 Local Setup Instructions (For Reviewers)

To run this application locally and view the triage algorithm in action:
Bash
# 1. Install dependencies
bundle install

# 2. Setup the local SQLite database
rails db:migrate
cd mission_prioritizer

# 3. Boot the local server and visit http://localhost:3000
rails server

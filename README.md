# Cloud Cost Optimizer (Greedy vs Dynamic Programming)

A full-stack portfolio project that compares two algorithmic approaches for cloud cost optimization:

- **Greedy Algorithm**
- **Dynamic Programming (DP)**

This project is built using **React + Node.js + Express** and is fully **stateless** (no database).

---

## 1) Project Objective

The goal is to simulate cloud resource allocation for CPU-based tasks and compare:

- how a fast local-choice strategy (Greedy) performs
- versus a globally optimal strategy (Dynamic Programming)

The app accepts user input, runs both algorithms on the backend, and presents clear results with a chart on the frontend.

---

## 2) Tech Stack

### Frontend
- React (Functional Components + Hooks)
- Axios
- Chart.js (`react-chartjs-2`)

### Backend
- Node.js
- Express.js

### Data Layer
- No database (in-memory request/response only)

---

## 3) Project Structure

```text
CCC_project_2/
├── client/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── InstanceForm.js
│   │   │   ├── TaskInput.js
│   │   │   ├── Results.js
│   │   │   └── ComparisonChart.js
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.css
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
├── server/
│   ├── algorithms/
│   │   ├── greedy.js
│   │   └── dp.js
│   ├── controllers/
│   │   └── optimizeController.js
│   ├── routes/
│   │   └── optimize.js
│   ├── server.js
│   └── package.json
├── package.json
└── README.md
```

---

## 4) Input Format

### Instances
Each instance has:
- `name` (string)
- `cpu` (number, > 0)
- `cost` (number, > 0)

### Tasks
- Array of CPU requirements (positive numbers)

Example request payload:

```json
{
  "instances": [
    { "name": "t2.small", "cpu": 2, "cost": 4 },
    { "name": "t2.medium", "cpu": 4, "cost": 7 },
    { "name": "t2.large", "cpu": 8, "cost": 10 }
  ],
  "tasks": [2, 1, 3, 2, 2]
}
```

---

## 5) Algorithm Report

## 5.1 Greedy Approach

**Logic:**  
For each task, pick the **cheapest instance** that can handle that task.

**Output:**  
- task-to-instance allocation
- total cost

**Strengths:**
- simple and fast
- easy to understand and implement

**Limitation:**
- local optimum for each task may not yield global minimum total cost

---

## 5.2 Dynamic Programming Approach

**Goal:** Minimize total cost for all tasks.

The DP relation used:
- `dp[i] = minimum cost to complete first i tasks`

Implementation also considers grouping consecutive tasks onto a single instance when CPU sum fits, which can outperform task-by-task greedy selection.

**Output:**
- optimal cost only (`dpCost`)

**Strengths:**
- finds globally better results for many inputs

**Trade-off:**
- higher computational complexity than greedy

---

## 5.3 Time Complexity (High-level)

- **Greedy:** roughly `O(T * I)` after sorting (or `O(I log I + T * I)`)
- **DP:** roughly `O(T^2 * I)` due to interval checks and instance scans

Where:
- `T` = number of tasks
- `I` = number of instances

---

## 6) Backend API

### Endpoint
`POST /api/optimize`

### Request
```json
{
  "instances": [...],
  "tasks": [...]
}
```

### Response
```json
{
  "greedyAllocation": [...],
  "greedyCost": 20,
  "dpCost": 17,
  "message": "DP found better solution"
}
```

Message values:
- `"DP found better solution"`
- `"Greedy is optimal"`

---

## 7) Frontend Features

- Modern dashboard layout (dark gradient theme)
- Dynamic add/remove instance rows
- Visible input labels: `name`, `cpu`, `cost`
- Task input via comma-separated values
- Real-time validation with friendly error messages
- Sample Data button
- Loading state while API call is in progress
- Results panel with allocation and cost comparison message
- Bar chart for Greedy vs DP cost comparison
- Responsive behavior for smaller screens

---

## 8) How to Run (Single Command)

From project root:

```bash
npm install
npm run dev
```

This starts:
- backend (`server`) on `http://localhost:5000`
- frontend (`client`) on `http://localhost:3000`

The frontend is connected to backend via proxy (`/api` -> `localhost:5000`).

---

## 9) Validation Rules

- Instances array cannot be empty
- Task list cannot be empty
- Every instance must have valid `name`, `cpu > 0`, `cost > 0`
- Every task value must be a positive number
- If no instance can satisfy a task/group, API returns a clear error

---

## 10) Sample Scenario

Instances:
- `A`: cpu=2, cost=5
- `B`: cpu=4, cost=9
- `C`: cpu=8, cost=20
- `D`: cpu=2, cost=1

Tasks:
- `2,2,2`

Expected behavior:
- Adding instance `D` reduces total cost significantly because both algorithms can pick a lower-cost valid option.

---

## 11) Learning Outcomes

This project demonstrates:

- practical full-stack integration without database dependency
- how algorithmic strategy impacts business cost
- clear separation of concerns (UI, service layer, controller, algorithm modules)
- beginner-friendly but production-style project structure

---

## 12) Future Improvements

- show DP allocation path (not only cost)
- add unit tests for algorithm modules
- add deployment scripts (Vercel + Render, etc.)
- add scenario presets for benchmarking

# Cloud Cost Optimizer using Greedy and Dynamic Programming

A beginner-friendly Python project that compares:
- **Greedy approach**: assign each task to the cheapest valid instance.
- **Dynamic Programming (Knapsack-style)**: compute the minimum total cost with a DP table.

This project is fully offline:
- No cloud APIs
- No keys
- No external services

## Problem Setup

Input data:
- Instances: `name`, `CPU capacity`, `cost`
- Tasks: list of CPU requirements

The script:
1. Allocates tasks using Greedy and prints task-to-instance mapping
2. Computes optimal cost with DP
3. Prints both costs and a conclusion
4. Shows a small text-based cost visualization

## How Greedy Is Used

For each task:
1. Filter all instances that can handle the task (`capacity >= task CPU`)
2. Pick the one with the smallest cost
3. Add that cost to total

Greedy is simple and fast, but may not always give the global optimum.

## How Dynamic Programming Is Used

We build a `dp` array where:
- `dp[c]` = minimum cost to achieve exactly `c` CPU using available instances

Transition:
- `dp[c] = min(dp[c], dp[c - instance_cpu] + instance_cost)` for all instances

This is similar to unbounded knapsack / minimum coin change.
It systematically explores combinations to find the minimum cost.

## Run the Project

From the project folder:

```bash
python cloud_cost_optimizer.py
```

Then choose:
- `1` for sample data
- `2` for custom user input

## Run the Frontend (Live GUI)

This project now includes a simple offline frontend using Tkinter.

```bash
python frontend.py
```

In the GUI:
- Enter instances: `name,cpu,cost;name,cpu,cost;...`
- Enter tasks: `1,2,3,4`
- Click **Run Optimizer**

The frontend directly calls backend logic from `cloud_cost_optimizer.py` and updates:
- Greedy task mapping table
- Greedy total cost
- DP optimal cost
- Conclusion

## Example Output (Short)

- Task -> instance mapping (Greedy)
- Greedy total cost
- DP optimal cost
- Conclusion about which is better

## Resume-Ready Bullet Point

- Built an offline Python cloud-cost optimizer that compares Greedy allocation and Knapsack-style Dynamic Programming, producing task-instance mappings and cost-optimality insights for CPU-based workloads.

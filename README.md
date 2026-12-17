# Line 35 Production Scheduling Simulator — V6 (Within-Setting Iterative Refinement)

A web-based production scheduling microworld for a behavioral study of how people seek information and refine their decisions after a demand surge (new rush orders).

- `index.html` — the simulator (single file, runs in the browser).
- `v6-parameters.html` — research parameters: study structure, setting S1, machine and maintenance rules, benchmarks, and data recorded.

Every participant plays the same setting (S1: 8 orders, Wednesday–Friday) five times. The opening state and the machines' random numbers are identical in every round, so the same decisions always give the same outcome. From Round 2 on, each day starts with the participant's decisions from the previous round filled in, and any of them can be changed. After each round the participant sees the order completion rate and prepared order profitability, each next to its highest possible value (these come from two different plans). Data are downloaded automatically after each round (CSV + JSON) and a summary CSV after Round 5.

Before running with participants, set `SHOW_RESEARCH_TOOLS = false` in `index.html` and remove the Research Parameters link.

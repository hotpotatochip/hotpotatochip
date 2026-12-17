# Zimeng Ye

I'm studying Information Science and Data Science at the University of Illinois Urbana-Champaign, with a minor in Computer Science. I expect to graduate in 2028.

I work with C++ and Python on search algorithms, data analysis and model evaluation. I'm interested in software engineering internships where I can work on automation and testing.

## Selected Projects

### 15-Puzzle Solver

UIUC CS 225 coursework · Fall 2026 · Private code ([course policy](https://courses.grainger.illinois.edu/cs225/fa2026/policy/syllabus/))

- **Tools** — C++, STL, breadth-first search (BFS), A* search
- **Approach** — I compared BFS with A* using Manhattan distance on 100 distinct boards, each generated with 12 random moves from the solved position.
- **Results** — Both solvers found equally short paths on every board. Across this sample, A* processed 930 states and BFS processed 111,844. I verified every move in both sets of paths.

### Maze Generator and Solver

UIUC CS 225 coursework · Fall 2026 · Private code ([course policy](https://courses.grainger.illinois.edu/cs225/fa2026/policy/syllabus/))

- **Tools** — C++, STL, union-find, breadth-first search
- **Approach** — I used randomized Kruskal's algorithm to generate mazes and BFS to find a path to the farthest reachable cell on the bottom row.
- **Results** — All 100 randomly generated 30 × 20 mazes had 599 passages. Every solution reached the bottom row without crossing a wall.

### Airline Customer Feedback Classification

UIUC CS 307 final project · Fall 2026 · [Repository](https://github.com/hotpotatochip/airline-feedback)

- **Tools** — Python, pandas, scikit-learn, TF-IDF
- **Approach** — I compared logistic regression and a linear SVM on 14,640 airline tweets. I grouped duplicate tweets together during five-fold cross-validation to prevent data leakage.
- **Results** — The SVM achieved 80.56% test accuracy and identified 1,652 of 1,836 complaints. It also flagged 199 neutral tweets, so I recommended human review before replying.

### LLM Governance and Agent Risk Assessment

Personal project with two teammates · Spring 2026 · [Repository](https://github.com/hotpotatochip/LLM-Risk-Assessment)

- **Tools** — Python, OpenAI API, SQLite, pandas
- **Approach** — We built an HR assistant that answered questions about five synthetic employee records. We checked its responses for exact matches to confidential salary values.
- **Results** — We ran eight scenarios and exported the responses to CSV for review. The exact-match check can miss salaries that the model rounds or spells out.

### Stock Strategy Backtester

Personal project · Fall 2026 · [Repository](https://github.com/hotpotatochip/stock-backtester)

- **Tools** — Python, pandas, SQLite, yfinance
- **Approach** — I built a tool to compare four trading strategies and measure how much of a stock's return came during market hours. It caches prices in SQLite and exports Excel reports.
- **Results** — I verified that compounding intraday and overnight returns reproduced the buy-and-hold portfolio value within $0.01.

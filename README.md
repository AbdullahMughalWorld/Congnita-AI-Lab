# Cognita AI Lab

An interactive, browser-based Artificial Intelligence laboratory built for the **CS 205 – Artificial Intelligence** course (BS Artificial Intelligence, Semester III) and the CASPAM Website Competition.

Cognita turns core AI concepts into hands-on visual experiments. Instead of only reading about algorithms, visitors can run them, inspect their decisions step by step, compare their behaviour, and explore practical AI applications.

## Highlights

- **AI agents and foundations:** Explore reflex, model-based, goal-based and utility-based agents, PEAS-style concepts, logic, probability and Bayes' rule.
- **Search and pathfinding:** Visualise BFS, DFS, Uniform Cost Search, Greedy Best-First Search, A*, and bidirectional BFS.
- **Games and decision-making:** Play against game AI and inspect Minimax and alpha-beta pruning decisions.
- **Machine learning playground:** Experiment with a neural-network playground, gradient descent and learning behaviour.
- **Knowledge and reasoning:** Explore rule-based inference, forward and backward chaining, semantic networks and unification.
- **Constraint satisfaction and optimisation:** Work with backtracking, heuristics, local search, simulated annealing and genetic algorithms.
- **Practical AI demos:** Try a route planner, an expert-system demo and a TF-IDF-based chatbot.
- **Experiments and evaluation:** Run seeded trials, compare performance using mean and standard deviation, and export experiment data as CSV.
- **Documentation and viva support:** Review algorithm explanations, architecture notes and viva questions.

## Technology

- HTML5
- CSS3 (responsive layouts, custom design system and animations)
- Vanilla JavaScript
- Canvas and SVG for interactive visualisations
- No JavaScript frameworks or external runtime libraries

The application is delivered as a self-contained `index.html` file. Google Fonts are loaded when an internet connection is available; system-font fallbacks are included.

## Run locally

No build step, package installation or backend server is required.

1. Clone this repository:
   ```bash
   git clone https://github.com/AbdullahMughalWorld/Congnita-AI-Lab.git
   ```
2. Open the project folder.
3. Double-click `index.html`, or open it in any modern web browser.

Most features work offline because the application logic is included in the HTML file. Internet access is only needed for the optional web fonts.

## Suggested demo flow

1. Start at the home page and review the project overview.
2. Open the search lab, draw a wall or maze, and compare A* with BFS.
3. Visit the games lab and inspect the AI's move evaluation.
4. Train a model in the neural-network playground.
5. Try the route planner.
6. Run an experiment and review its chart and exported results.

## Project structure

```text
Congnita-AI-Lab/
├── index.html    # Complete application: interface, styles, logic and interactive labs
└── README.md     # Project overview and usage instructions
```

## Learning references

- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson, 2021.
- Edward H. Shortliffe, *Computer-Based Medical Consultations: MYCIN*, 1976.

AI-assisted tools were used during development as permitted by the course. The project team should review, test and be prepared to explain the implementation and algorithms.

## Contributing

Suggestions, bug reports and improvements are welcome. For substantial changes, please open an issue first so the proposed change can be discussed.

## License

No license has been specified yet. All rights remain with the project owner unless a license is added to this repository.

# Python Adventures 🐍

A project-based Python course for a young beginner. Learn by predicting, running,
changing, and creating code. No API key or paid service required. With VS Code, you can learn locally without a cloud account; Colab is an optional browser-based alternative.

## Start here

Open the notebooks in order. Aim for 20–30 minutes per session, and take longer
when a project is fun. Don't rush. Each lesson has runnable examples, a coding
challenge, a check or test, and a mini-project.

| Notebook | Learn | Build | Open in Colab |
| --- | --- | --- | --- |
| [01 · Hello, Python](notebooks/01_first_steps.ipynb) | print, arithmetic, variables | Scoreboard | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/01_first_steps.ipynb) |
| [02 · Words and numbers](notebooks/02_words_numbers.ipynb) | strings, types, input | Player card | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/02_words_numbers.ipynb) |
| [03 · Decisions](notebooks/03_decisions.ipynb) | comparisons, if/elif/else | Rock-paper-scissors | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/03_decisions.ipynb) |
| [04 · Loops](notebooks/04_loops.ipynb) | for, while, random | Number guessing robot | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/04_loops.ipynb) |
| [05 · Lists](notebooks/05_lists.ipynb) | lists, indexes, aggregations | Tournament tracker | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/05_lists.ipynb) |
| [06 · Functions](notebooks/06_functions.ipynb) | parameters, return, testing | Scoring engine | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/06_functions.ipynb) |
| [07 · Quiz game](notebooks/07_quiz_game.ipynb) | dictionaries, combining skills | Geography quiz | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/07_quiz_game.ipynb) |
| [08 · Robot maze](notebooks/08_robot_maze.ipynb) | grid logic, functions, game rules | Custom puzzle game | [Open](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/notebooks/08_robot_maze.ipynb) |

## Practice missions

After a lesson, try its [self-checking practice companion](practice/README.md). Start with [Practice 01 in Colab](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/practice/01_first_steps_practice.ipynb). The practice roadmap covers all eight lessons; practice 01 is the pilot.

## Use Google Colab (no local setup)

Click **Open** beside any lesson above to open the GitHub notebook in Colab.
Sign in with an appropriate parent-managed Google account if required, and choose
**File → Save a copy in Drive** to keep a personal working copy. Work through it
by running the cells in order. Changes to a Drive copy do not automatically
change the original GitHub notebook.

## Setup for a parent (VS Code on macOS)

1. Install [Python 3](https://www.python.org/downloads/) and [VS Code](https://code.visualstudio.com/).
2. Open the cloned repository folder in VS Code. Install Microsoft's **Python** and **Jupyter** extensions (VS Code suggests them).
3. Open the integrated terminal inside the repository and run:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

4. Open `notebooks/01_first_steps.ipynb`. Click **Select Kernel** in the upper right,
   choose **Python Environments**, then select the repository's `.venv`. If it is not
   listed, reload VS Code or use the Python: Select Interpreter command first.
5. Run the first cell using its play button or Shift+Enter. If a notebook asks to
   install ipykernel, install it into this environment.

Only ipykernel is needed. The notebooks use standard Python. Internet access is
needed for the initial installation, but not for the lessons themselves.

## Learning routine

- Read the short explanation and predict the output.
- Run the example, then change one thing.
- Try the TODO challenge without looking up a full solution.
- Run the following check. A failed check is a hint, not a bad grade.
- Build the mini-project. Save your notebook.
- If stuck, ask for a hint and share the code or error message, not the answer.

## Tips for a parent

The starter notebooks contain no personal details. If the repository is public, keep the learner's completed work and any personal information in a private local folder or private repository. Let the learner work through the notebooks in their
local clone; a separate GitHub account is not needed. Use Git for backups if
helpful. Don't solve the challenges for them. Ask them to explain what each line
does, try small experiments, and take pride in debugging.

Interactive input examples are commented out by default so running all cells
doesn't pause. Challenge starter cells intentionally won't pass their checks
until the learner completes them.

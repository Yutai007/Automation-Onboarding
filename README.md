# Scotty Delivery — Automation Team Onboarding

Welcome to the Automation team! This onboarding introduces the tools and mathematical ideas behind delivery automation, from basic Python programming to reinforcement learning (RL). You will work through a small simulated delivery environment, find a shortest route, train a simple predictive model, and teach an agent to navigate using rewards.

**Estimated time:** 60 minutes for the notebook, plus initial software setup. No prior machine learning experience, GPU, paid API, or specialized hardware is required. Beginners are encouraged to experiment with the examples rather than memorize everything.

## 1. Fork the repository

1. Create or sign in to your [GitHub account](https://github.com/).
2. Open [Automation-Onboarding](https://github.com/Yutai007/Automation-Onboarding).
3. Click **Fork** in the upper-right corner, select your personal account, and click **Create fork**.
4. Open your new fork and copy its HTTPS URL from **Code → HTTPS**.

A fork is your own GitHub copy of the project. A clone is a local copy on your computer. You will make changes to your fork without affecting the original repository.

## 2. Install the development tools

Skip any installation if the tool is already working on your computer. Use the native instructions for your operating system; Windows users do not need WSL.

| Tool | Purpose | Download |
| --- | --- | --- |
| Git | Version control and cloning | [git-scm.com](https://git-scm.com/downloads) |
| Visual Studio Code | Editor and notebook interface | [VS Code](https://code.visualstudio.com/download) |
| Python | Programming language and runtime | [Python](https://www.python.org/downloads/) |
| Jupyter | Interactive execution of notebook cells | Installed in Section 4 |

Python 3.11 or 3.12 is recommended for a consistent environment. A newer supported Python 3 version may also work.

### Windows

- Install Git for Windows and VS Code using their installers.
- Install Python from python.org. If the installer offers **Add Python to PATH**, enable it.
- Reopen your terminal after installation. Use **PowerShell** in the instructions below.

```powershell
git --version
py -3 --version
```

If `py` is not available but `python --version` reports Python 3, use `python` in place of `py -3` below.

### macOS

- Download VS Code for your Mac (Apple Silicon or Intel), then move it to Applications.
- Install Python from python.org. If you already use Homebrew, `brew install python git` is an alternative.
- If Git is missing, run `xcode-select --install` in Terminal and complete the installation.

```bash
git --version
python3 --version
```

### Linux

Install VS Code using the appropriate package from its [download page](https://code.visualstudio.com/download). Use your distribution's package manager to install Git and Python.

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install git python3 python3-venv python3-pip
```

Fedora:

```bash
sudo dnf install git python3 python3-pip
```

Arch Linux:

```bash
sudo pacman -S git python python-pip
```

Verify the installation:

```bash
git --version
python3 --version
```

### VS Code extensions (all operating systems)

Open VS Code, select **Extensions** in the sidebar, and install both Microsoft extensions:

- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

The Jupyter extension provides the notebook interface. The Python environment and kernel installed below actually execute your code.

## 3. Clone your fork

Open a terminal in a folder where you want to keep the project. Replace `YOUR_USERNAME` with your GitHub username (or use the HTTPS URL copied from your fork).

```bash
git clone https://github.com/YOUR_USERNAME/Automation-Onboarding.git
cd Automation-Onboarding
```

Open VS Code and select **File → Open Folder**, then choose the `Automation-Onboarding` folder. Alternatively, if the `code` command is available, run `code .`.

In VS Code, open **Terminal → New Terminal**. Run `git remote -v` to confirm that `origin` points to your fork, not the original repository.

## 4. Create a Python environment and install Jupyter

A virtual environment isolates this project's Python packages from the rest of your computer. We use the built-in `venv` module; Anaconda is not required.

Run the following commands from the repository folder. Choose only the block for your operating system.

### Windows (PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install notebook ipykernel numpy matplotlib
```

### macOS / Linux

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install notebook ipykernel numpy matplotlib
```

These commands deliberately use the environment's Python directly, so shell activation and PowerShell execution-policy changes are unnecessary. `pip` installs Python packages; `notebook` provides Jupyter's browser interface; `ipykernel` enables Python notebook execution; NumPy and Matplotlib provide numerical computation and visualization.

Verify the packages:

**Windows:**

```powershell
.\.venv\Scripts\python.exe -c "import numpy, matplotlib, ipykernel; print('Setup complete!')"
```

**macOS / Linux:**

```bash
./.venv/bin/python -c "import numpy, matplotlib, ipykernel; print('Setup complete!')"
```

## 5. Open and run the notebook

1. Open [Scotty_Delivery_Automation_Onboarding.ipynb](./Scotty_Delivery_Automation_Onboarding.ipynb) in VS Code.
2. If prompted, trust the workspace after confirming it is your intended repository.
3. Click **Select Kernel** in the upper-right corner of the notebook, select **Python Environments**, and choose `.venv`. If necessary, use **Python: Select Interpreter** from the Command Palette and select the environment's Python executable.
4. Read the notebook from top to bottom. Use **Shift + Enter** to execute a cell and move to the next one.
5. Complete the small experiments and compare your results with the original outputs. Save your work with Ctrl+S (Windows/Linux) or Cmd+S (macOS).

Notebook cells share a running Python kernel. Running cells out of order can cause undefined variables or stale results. Use **Restart Kernel** and **Run All** when you need a clean execution.

Alternatively, if you prefer Jupyter in your browser, run `.\.venv\Scripts\python.exe -m notebook` on Windows or `./.venv/bin/python -m notebook` on macOS/Linux from the repository folder. Open the notebook from the resulting local Jupyter page.

## 6. Curriculum

| Section | Duration | What you will learn |
| --- | ---: | --- |
| Jupyter notebooks | 5 min | Code cells, Markdown, shared execution state |
| Python fundamentals | 10 min | Variables, collections, functions, classes |
| NumPy and visualization | 5 min | Arrays, grid representation, plotting |
| Search and optimization | 10 min | Graphs, BFS, shortest paths |
| Machine learning | 10 min | Linear regression, loss, gradient descent |
| Reinforcement learning | 15 min | States, actions, rewards, Q-learning |
| Final experiment | 5 min | Modify training parameters and evaluate results |
| **Total** | **60 min** | |

## 7. Theoretical backbone

### 7.1 Modeling an automation problem

Before choosing an algorithm, define the information available to the system, its possible decisions, the constraints it must obey, and the objective it should optimize. In the notebook, a delivery environment is represented by a grid of traversable and blocked cells. An agent moves between valid cells to reach a destination. This is a simplified teaching model, not our production system.

### 7.2 Classical search and optimization

A grid can be modeled as a graph $G=(V,E)$, where vertices represent positions and edges represent legal movements. A route is a sequence of adjacent vertices from the start to the destination. For a route $P$, the objective is to minimize total edge cost:

$$C(P)=\sum_{e\in P}c(e).$$

Breadth-first search (BFS) explores vertices in increasing distance from the starting vertex. If every edge has equal positive cost, BFS finds a shortest path in $O(|V|+|E|)$ time using adjacency lists. For unequal nonnegative costs, Dijkstra's algorithm is a better fit; A* can use a suitable heuristic to guide search.

### 7.3 Supervised machine learning

Rather than explicitly programming every prediction, we can learn a model from data. For example, we might predict delivery time $y$ from distance $x$ using a linear model:

$$\hat y=wx+b.$$

The mean squared error measures prediction quality on $n$ observations:

$$L(w,b)=\frac{1}{n}\sum_{i=1}^{n}(wx_i+b-y_i)^2.$$

Gradient descent updates the parameters in the direction of decreasing loss:

$$\theta\leftarrow\theta-\eta\nabla_\theta L,$$

where $\theta=(w,b)$ and $\eta$ is the learning rate. Evaluating on held-out data helps determine whether the model generalizes beyond its training observations.

### 7.4 Reinforcement learning

Reinforcement learning concerns sequential decisions. An agent interacts with an environment, receives rewards, and learns a policy that aims to maximize cumulative reward. A Markov decision process (MDP) describes the problem using states $S$, actions $A$, transition dynamics $P$, rewards $R$, and a discount factor $\gamma$.

The objective is to maximize expected discounted return:

$$\mathbb{E}_\pi\left[\sum_{t=0}^{\infty}\gamma^t r_{t+1}\right].$$

Q-learning estimates the value of taking action $a$ in state $s$. After observing reward $r$ and next state $s'$, its update is:

$$Q(s,a)\leftarrow Q(s,a)+\alpha\left[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\right].$$

Here $\alpha$ is the learning rate; the future-value term is zero for terminal states. An epsilon-greedy policy balances exploration (trying random actions) and exploitation (choosing an action with the highest estimated value).

### 7.5 Choosing the right approach

| Approach | Appropriate when |
| --- | --- |
| Classical search / optimization | The environment and constraints are known and an explicit objective can be optimized. |
| Supervised learning | Examples of inputs and desired outputs are available. |
| Reinforcement learning | Decisions have sequential consequences and performance can be evaluated through interactions and rewards. |

RL is not automatically better than classical algorithms. For the notebook's known deterministic grid, BFS is simpler and guarantees a shortest path. Real delivery automation may combine search, optimization, learned predictions and policies. Safety, constraints, uncertainty, and validation must be considered before any deployment.

## 8. Save your progress to GitHub

Save the notebook in VS Code. If this is your first time using Git, configure your identity using your own name and GitHub email (a GitHub-provided noreply address is also fine):

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
```

Commit and push the notebook to your personal fork:

```bash
git status
git add Scotty_Delivery_Automation_Onboarding.ipynb
git commit -m "Complete automation onboarding"
git push
```

Authenticate through GitHub's browser or credential-manager prompt if requested. GitHub account passwords cannot be used for HTTPS Git authentication. Do not commit `.venv`, credentials, or unrelated files. You can share your fork with a team lead if requested; no pull request to the original repository is necessary for personal practice.

## 9. Troubleshooting

| Problem | Suggested fix |
| --- | --- |
| `git`, `python3`, `python`, or `py` not found | Check installation and PATH, then restart VS Code or the terminal. |
| `No module named venv` or `ensurepip` unavailable | On Ubuntu/Debian install `python3-venv`; use the matching package if using a specific Python version. |
| `externally-managed-environment` | Install packages using the `.venv` Python commands in Section 4, not system pip. |
| `ModuleNotFoundError` | Check the selected notebook kernel and reinstall packages into `.venv` if necessary. |
| No Python kernel visible | Install the Microsoft Python and Jupyter extensions and ensure `ipykernel` is installed in `.venv`. Reload VS Code. |
| `NameError` or unexpected notebook outputs | Restart the kernel and run cells from top to bottom. |
| Git push permission denied | Confirm `origin` points to your personal fork and authenticate as your GitHub account. |
| `code` command not found | Open the folder using the VS Code graphical interface instead. |

If you are still stuck, ask the Automation team for help and include your operating system, the command or cell that failed, and the exact error message (remove credentials or tokens first).

## 10. Optional further reading

These resources are not required to complete onboarding:

- [GitHub: Fork a repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [VS Code: Jupyter notebooks](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
- [NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html)
- [Matplotlib tutorials](https://matplotlib.org/stable/tutorials/index.html)
- [Sutton and Barto: Reinforcement Learning — An Introduction](http://incompleteideas.net/book/the-book-2nd.html)

## Completion checklist

- [ ] Forked and cloned the repository.
- [ ] Set up Python, VS Code, Jupyter, and the project environment.
- [ ] Executed the notebook from beginning to end.
- [ ] Attempted the exercises and final experiment.
- [ ] Can explain the difference between classical search, supervised learning, and reinforcement learning.
- [ ] Saved and pushed the completed notebook to your fork.

Welcome to the Scotty Delivery Automation team!

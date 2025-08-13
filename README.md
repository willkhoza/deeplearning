# Deep Learning (Educational)
## PyTorch Tutorials

This repo is set up for learning and quick experiments. Instructions assume **Ubuntu Linux**; adapt for macOS/Windows as needed.

I’m revisiting **deep learning fundamentals** and collecting a bunch of **self-contained mini-projects** here. Each project is designed so you can drop in anywhere and still make progress. Harder projects may *depend conceptually* on earlier ones, but each project stands on its own with its own README, dataset pointers, and runnable code.

---

## Teaching Approach & Influences

I’m aiming to combine the best of several excellent teaching styles while optimizing for *modularity* and *practical entry points*:

- **Daniel Godoy** ([Deep Learning with PyTorch Step-by-Step](https://pytorchstepbystep.com)) 
  - *What I like:* Clear, progressive build-ups.  
  - *My tweak:* Avoid strong inter-project coupling so a reader can start mid-stream without prior context.

- **Andrej Karpathy** ([Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI))
  - *What I like:* Bottom-up, from-scratch intuition and code-first pedagogy.  
  - *My tweak:* Add scaffolding and structure for newcomers to follow a cohesive path.

- **Sebastian Raschka**  ([Master and Build Large Language Models](https://www.manning.com/livevideo/master-and-build-large-language-models))
  - *What I like:* Accessible explanations and breadth of coverage.  
  - *My tweak:* Go deeper where needed (implementation details, ablations, and tests) to move beyond surface-level treatments.

- **Magnus Erik Hvass Pedersen** ([Hvass-Labs/TensorFlow-Tutorials](https://github.com/Hvass-Labs/TensorFlow-Tutorials))  
  - *What I like:* Tutorial clarity and stepwise progression.  
  - *My tweak:* Use **PyTorch-first** and update patterns that feel dated, while keeping the excellent tutorial pacing.

**Design principles for this repo**
1. **Self-contained projects**: each has its own README, entry script/notebook, and minimal external assumptions.  
2. **From-scratch + library parity**: show both raw implementations (for learning) and clean PyTorch versions (for practice).  
3. **Small, testable increments**: unit tests or sanity checks wherever reasonable.  
4. **Reproducibility**: pinned deps where it matters; seed control in examples.  
5. **Pragmatism**: embrace simple baselines before fancy tricks; emphasize measurement and ablations.

---

## Quickstart

> **Why `uv`?**  
> [`uv`](https://github.com/astral-sh/uv) is a fast Python package manager that also creates and manages virtual environments.

1) Install `uv` 

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2) Create and activate a Python 3.11 virtual environment

```bash
uv venv -p 3.11
source .venv/bin/activate
```

3) Install dependencies

```bash
uv pip install -r requirements.txt
```

4) Install Graphviz (for visualizations)

```bash
sudo apt-get update && sudo apt-get install -y graphviz
```

5) Install Jupyter
```
uv pip install jupyter
```

License

    MIT

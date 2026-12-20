# Master Thesis: Visual Explorer for Rule-Based XAI

An interactive web interface for LORE_sa explanations. It links a 2D projection of the synthetic neighbourhood generated around a prediction to the surrogate decision tree and the rules that explain it.

## Overview

- **Goal:** local explainers such as LORE_sa generate a synthetic neighbourhood around an instance and train a surrogate decision tree on it. Their output (rules, counterfactual rules, fidelity, feature importance) is hard to read as text. This thesis designs and implements an interactive visualization framework for exploring the neighbourhood and the surrogate model.
- **Approach:** a modified copy of the LORE_sa library with an added `webapp` subpackage: a FastAPI backend plus a D3.js front end, launched from Python or a Jupyter notebook.
- **Context:** Master's thesis, MSc in Data Science and Business Informatics, University of Pisa, A.Y. 2024/25. Supervisor: Salvatore Rinzivillo. Defended on 4 December 2025.
- **Status:** Completed (A.Y. 2024/25), not maintained.

## Thesis

**Interactive visual interfaces for synthetic neighbourhoods and rule based explanations** ([PDF](thesis%20text/Alessandro_Carella_Master_thesis.pdf)). The LaTeX source is in `thesis text/`.

- **Explainer:** LORE_sa (Stable and Actionable LOcal Rule-based Explanations) runs a genetic algorithm to generate several neighbourhoods, trains one decision tree per neighbourhood and merges them into a single surrogate. From the merged tree it extracts a factual rule and counterfactual rules, filtered by actionability constraints.
- **Configuration interface:** a vertically stacked, progressive-disclosure workflow in seven stages: dataset, classifier, classifier hyperparameters, instance features, explanation parameters, dimensionality-reduction parameters and visualization toggles.
- **Coordinated views:** a 2D scatter plot of the neighbourhood (always shown) linked to a surrogate-tree view. Selection and highlighting work in both directions between the scatter plot and the tree.
- **Evaluation:** two use-case walkthroughs (Iris with a Random Forest for teaching; California Housing for a data scientist) and a qualitative comparison with explAIner, XAutoML, SUBPLEX, FIPER and DeforestVis. The stated difference is the bidirectional scatter plot and tree coordination, where the other tools coordinate in one direction only.
- **Limitations:** the system explores explanations that are already generated. It has no threshold modification, tree editing or split adjustment, and uses static highlighting rather than animated traversal.
- **Future work:** multi-coloured branch encoding, a horizontal partition layout, a hybrid visualization mode, threshold-based leaf filtering, clustering-based colouring, textual rule export, and controlled user studies.

## Features

- Built-in demo datasets: iris, wine, breast_cancer, diabetes, adult, adult_5, german, california_housing_3, california_housing_11 (from scikit-learn and OpenML).
- Black-box classifiers to train in the interface: RandomForestClassifier, LogisticRegression, SVC, KNeighborsClassifier, GradientBoostingClassifier, with editable hyperparameters.
- Explanation parameters: neighbourhood size, granularity of the Voronoi decision-boundary background, overlay of the original dataset, keeping duplicate instances.
- Neighbourhood projection with UMAP, PCA, t-SNE or MDS.
- Three surrogate-tree views: Tree Layout, Rule and Counterfactual Rules Centred, and Rule Centred.
- Use with your own model and data through `interactive_explanation`, either in the browser or embedded in a Jupyter notebook.

## Tech Stack

Python 3.9, FastAPI, Uvicorn, scikit-learn, umap-learn, DEAP, Jupyter; JavaScript with D3.js v7, served by `serve` on Node.js 20.15.1; LaTeX for the thesis.

## Getting Started

### Requirements

- Python 3.9
- Node.js 20.15.1 with npm on the `PATH` (developed with npm 10.7.0)

### Installation

The repo has no requirements file. These are the packages the code imports, unpinned:

```bash
cd code
pip install fastapi uvicorn pydantic scikit-learn numpy pandas scipy umap-learn deap shapely joblib bitarray networkx scikit-image ipython requests jupyter
```

The front-end dependencies are installed automatically (`npm install` in `lore_sa/webapp/npm/`) the first time the web app starts.

### Running

`lore_sa` is imported from the working directory, so run the notebooks from inside `code/`.

```bash
jupyter notebook webappTest.ipynb
```

`webappTest.ipynb` runs the demo:

```python
from lore_sa.webapp import Webapp
webapp = Webapp()
webapp.launch_demo()  # launch_demo(inJupyter=True) embeds the interface in the notebook
```

This starts the API on port 8000 (docs at http://localhost:8000/docs) and the interface on http://localhost:8080, which opens in the default browser.

To explain your own model, wrap it and call `interactive_explanation`:

```python
from lore_sa.lore import TabularGeneticGeneratorLore

tabularLore = TabularGeneticGeneratorLore(bbox, dataset)
tabularLore.interactive_explanation(x, inJupyter=False)
```

`test_bench.ipynb` needs an `adult.csv` file that is not in the repo.

## Project Structure

```
code/                    LORE_sa library (modified copy) plus the notebooks
  lore_sa/               explainer: neighbourhood generators, surrogate, encoders, rules
  lore_sa/webapp/        FastAPI backend (routes/, Webapp class) and npm/ D3 front end
  webappTest.ipynb       demo launcher
  DS User Case.ipynb     example of interactive_explanation on a custom model
  test_bench.ipynb       development notebook
thesis text/             LaTeX source, figures and PDF of the thesis
pacmap.ipynb             PaCMAP experiment on iris, not used by the web app
```

The code in `code/lore_sa/` outside `webapp/` is a modified copy of [LORE_sa](https://github.com/kdd-lab/LORE_sa) by KDD Lab. The exact upstream version it was copied from is not recorded.

## License

[MIT](LICENSE) for the author's own code. The LORE_sa code copied into `code/lore_sa/` remains under the terms of the upstream project.

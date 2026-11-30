# Ensemble Methods for AI Product Managers

Practise everything from the ensemble-methods lecture on a new case: **Bingely**, a (fictional) streaming service that wants to know which subscribers are about to cancel. You fill in short blanks in prepared notebooks, run them cell by cell, and answer product questions. There are no functions to write and no long reading.

## Learning Objectives

By the end of this repository, you should be able to:

- Explain why **one decision tree is shaky**, and show it: same task, slightly different data, different tree.
- Explain **bagging / random forest** (a crowd of independent trees that vote) and **boosting** (a relay of small trees, each fixing the last ones' mistakes).
- Train a random forest, scikit-learn gradient boosting, **XGBoost** and **LightGBM**, and see that switching library is a one-line change.
- Recognise when more trees stop helping (forest) and when more rounds start hurting (boosting).
- Read feature importance correctly: what the model *relies on*, not what *causes* churn.
- Translate AUC into a business number, weigh accuracy against explainability, speed and maintenance, and write a ship / pilot recommendation.

## Learning Path

Work through the notebooks in order. Each takes about 40–45 minutes.

| File / Folder | Description |
|---|---|
| [**1 - One Tree vs a Forest**](1_one_tree_vs_a_forest.ipynb) | The overfitting tree, three shaky trees, random forest, how many trees, one knob, feature importance ≠ cause. |
| [**2 - Boosting: XGBoost & LightGBM**](2_boosting_xgboost_lightgbm.ipynb) | The relay idea, scikit-learn gradient boosting, XGBoost, LightGBM, a speed check, too many rounds. |
| [**3 - The AI Launch Committee**](3_launch_committee.ipynb) | Six models on one leaderboard, cancellers in the top 250, AUC → euros, explainability, your decision card. |

### How the notebooks work

| Marker | Meaning |
|---|---|
| ▶️ **Run** | Just run the cell. |
| ✏️ **Your turn** | Replace every `___` with your answer, then run. |
| ✅ **Check** | Tells you if you got it right, with a hint if not. |
| 🧠 **Think** | A PM question: write 1–3 sentences in the answer cell below it. |

### Additional Folders and Files

| File / Folder | Description |
|---|---|
| [**Data**](data/) | `bingely_subscribers.csv` (5,000 synthetic subscribers) and its data dictionary. |
| [**Solutions**](solutions/) | All three notebooks, solved, with outputs and sample answers. |
| [**pyproject.toml**](pyproject.toml) | Project configuration and dependencies. |
| [**uv.lock**](uv.lock) | Dependency lock file. |

## Setup

Use [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.5 or newer and Python 3.13 (uv downloads it for you).

> [!NOTE]
> Text in angle brackets like `<repo-name>` is a **placeholder**. Replace it, including the `< >`.

### 1. Create the Repository from the Template

Click **Use this template** on GitHub, set yourself as the **Owner**, choose a name, disable **Include all branches**, and click **Create repository**.

### 2. Clone the Repository

```bash
git clone <copied-ssh-url>
```

### 3. Install the Dependencies

```bash
cd <repo-name>
uv sync
```

This also installs **XGBoost** and **LightGBM**, in the exact versions the notebooks were tested with (from `uv.lock`). With other versions, some scores can differ in the 3rd decimal. The ✅ checks still work, because they test your logic and print your own numbers.

> [!TIP]
> **Mac users:** if `import lightgbm` fails with a message about `libomp`, run `brew install libomp` once and restart the notebook kernel.

### 4. Open the Notebooks

```bash
code .
```

Open `1_one_tree_vs_a_forest.ipynb` and select the Python environment created by `uv sync` (`.venv`) as the kernel. Run the cells from top to bottom with `Shift + Enter`.

> [!TIP]
> If `uv sync` complains about the Python version, run `uv self update` and try again.

## References & Further Reading

- [MLU-Explain: Random Forest](https://mlu-explain.github.io/random-forest/): an interactive, visual explanation of bagging and random forests.
- [scikit-learn: Ensemble methods](https://scikit-learn.org/stable/modules/ensemble.html): random forests, gradient boosting and voting.
- [XGBoost documentation](https://xgboost.readthedocs.io/) and [LightGBM documentation](https://lightgbm.readthedocs.io/): the two boosting libraries from notebook 2.

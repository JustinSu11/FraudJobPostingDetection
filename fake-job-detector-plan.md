# Fake Job Posting Detector — Project Plan

Goal: given a job posting, output a probability/confidence that it's fake, using the Kaggle EMSCAD dataset for training/eval, and (later) live Indeed postings for demo inference.

Rule for this doc: each phase lists what you need to figure out and what to look up. No code, no exact steps — that's the point. Check things off as you go, and come back here when you're stuck instead of restarting from scratch.

---

## Phase 0 — Environment setup
- [ ] Set up a Python virtual environment for this project (don't pollute your global Python install)
- [ ] Look up: `venv` or `conda`, and a `requirements.txt` / `pyproject.toml` for tracking dependencies
- [ ] Decide where you'll run this — local machine, Colab, or something else — and confirm you can install packages there

## Phase 1 — Get and understand the data
- [ ] Download the Kaggle EMSCAD "Real or Fake Job Postings" dataset
- [ ] Load it into a notebook/script and actually look at it before doing anything else
- [ ] Look up: `pandas` basics — `read_csv`, `.head()`, `.info()`, `.describe()`
- [ ] Answer for yourself: how many columns are there, which ones are text vs. structured/categorical, how many rows are labeled fake vs. real, are there missing values?
- [ ] Write down (in a notes file) what you notice — this becomes your "data understanding" story for interviews

## Phase 2 — Clean and prepare the data
- [ ] Decide what to do with missing values per column (drop the row? fill with a placeholder? depends on the column)
- [ ] Look up: difference between handling missing *text* fields vs. missing *categorical/numeric* fields
- [ ] Split the data into train and test sets BEFORE you do any feature engineering that "looks at" the whole dataset (this matters — look up why "data leakage" is a problem)
- [ ] Look up: `train_test_split` in scikit-learn, and the `stratify` parameter (important here because the classes are imbalanced)

## Phase 3 — Baseline text model
- [ ] Pick one text field to start with (e.g. job description) — don't combine everything yet
- [ ] Look up: TF-IDF, what it does conceptually (turning text into numeric features based on word importance), and `TfidfVectorizer` in scikit-learn
- [ ] Look up: logistic regression for binary classification — what it outputs (`predict` vs `predict_proba`) and why `predict_proba` matters for your "confidence score" requirement
- [ ] Train this baseline on the training set only
- [ ] Do NOT evaluate on accuracy — look up why accuracy is misleading on imbalanced classes, and look up precision, recall, and F1 score instead
- [ ] Get a baseline precision/recall/F1 number and write it down — this is what you'll try to beat

## Phase 4 — Add structured features
- [ ] Look at the non-text columns again (salary listed?, company logo present?, telecommuting flag, etc.) — which ones seem like they could signal "fake"?
- [ ] Look up: how to combine numeric/categorical features with your text-based TF-IDF features in one model (hint: scikit-learn's `ColumnTransformer` or manually concatenating feature matrices)
- [ ] Retrain and compare precision/recall/F1 to your Phase 3 baseline — did structured features help, hurt, or do nothing?
- [ ] Note which individual features seem most useful — you'll want this for the "explainability" step later

## Phase 5 — Try a stronger model (optional, only after baseline works)
- [ ] Look up: XGBoost or a gradient-boosted tree model as a step up from logistic regression
- [ ] Only try this AFTER you have a working, evaluated baseline — don't skip ahead
- [ ] Compare results to your baseline — is the added complexity actually worth it? (This tradeoff reasoning matters more than the model choice itself)

## Phase 6 — Pick a decision threshold
- [ ] `predict_proba` gives you a probability, not a label — you need to decide at what probability you call something "fake"
- [ ] Think through: what's worse for your use case, flagging a real job as fake (false positive) or missing an actual fake job (false negative)?
- [ ] Look up: precision-recall curve, and how to pick a threshold based on which error type you care about more
- [ ] Write down your chosen threshold and your reasoning — this is a real interview talking point

## Phase 7 — Explainability
- [ ] Pick one method to show *why* a posting was flagged, not just the score
- [ ] Look up: for logistic regression, feature coefficients/weights; for tree models, feature importances; or look up SHAP if you want to go further
- [ ] Get it working on a few individual examples — can you explain in plain English why the model flagged a specific posting?

## Phase 8 — Live inference on real postings
- [ ] Pull a handful of current postings using the Indeed connector/API you already have access to
- [ ] Run them through your trained model to get a score — remember, this is inference only, you don't have ground truth labels for these
- [ ] Look up: how to save/load a trained scikit-learn model (`joblib` or `pickle`) so you're not retraining every time you want to score something new
- [ ] Sanity check a few results by hand — do the scores roughly match your own judgment of the posting?

## Phase 9 — Frontend
- [ ] Decide the smallest possible UI: a table of postings with a risk score column is enough, don't over-scope this
- [ ] Look up: how to serve your trained model's predictions from a simple backend endpoint (FastAPI is a reasonable choice given your Python work here)
- [ ] Connect your React frontend to that endpoint — this is the part you already know how to do

---

## Things to have ready for interviews when this is done
- Your baseline vs. improved model metrics (precision/recall/F1, not accuracy)
- Why you picked your decision threshold
- Which features mattered most and why
- One thing that didn't work and why you moved on from it

# 60-Day AI/ML Roadmap — Hybrid (MacBook Pro M5 + Free Cloud)

**Who this is for:** A CS professional, complete beginner in ML/AI, who learns by building.
**Time budget:** ~2 hours/day (45–60 min learning + 60–75 min hands-on). Weekly review days are deliberately light — use them to catch up. Falling 1–2 days behind is normal; the buffer days absorb it.
**Hybrid rule of thumb:** Work **local** by default. Switch to **cloud (Colab/Kaggle)** only when a task needs a CUDA GPU or a training run exceeds ~30 minutes locally.

---

## Hybrid Setup — Where Things Run

| Workload | Where | Tool |
|---|---|---|
| Pandas, SQL, stats, scikit-learn | 🖥 Local | Jupyter / VS Code |
| Small neural nets, Karpathy series | 🖥 Local | PyTorch (MPS backend) |
| Running open LLMs (chat, embeddings, RAG) | 🖥 Local | Ollama / LM Studio / MLX |
| GPU training runs, fine-tuning, CUDA-only code | ☁️ Cloud | Colab (free T4), Kaggle (free weekly GPU quota) |
| Datasets + competitions | ☁️ Cloud | Kaggle |

**Core resources used in this plan** (all free): Kaggle micro-courses, 3Blue1Brown (YouTube), SQLBolt, Andrew Ng's *Machine Learning Specialization* (Coursera, auditable free), Andrej Karpathy's *Neural Networks: Zero to Hero* (YouTube), Hugging Face Course.
> ⚠️ Course platforms update content regularly — verify current versions before starting each one.

---

## Milestones

- **Day 7** — Working data environment + first analysis notebook on GitHub
- **Day 21** — Published EDA project (portfolio piece #1)
- **Day 35** — Classical ML project + Kaggle submission (portfolio piece #2)
- **Day 52** — A GPT you built and trained yourself, from scratch
- **Day 60** — Working RAG app + fine-tuned model + capstone repo (portfolio piece #3)

---

# WEEK 1 — Environment + Python Data Stack (Days 1–7)
**Goal:** Fully working local + cloud setup; comfortable with NumPy/Pandas.

**Day 1 — Setup day** 🖥☁️
Learn: Skim PyTorch MPS docs + Colab intro.
Build: Install miniforge (or uv) + Jupyter + VS Code. Create GitHub repo `ml-60-days`. Create Colab + Kaggle accounts, verify free GPU works. Install Ollama, pull a small model (e.g., `llama3.2:3b`) and chat with it locally.

**Day 2 — NumPy** 🖥
Learn: NumPy quickstart — arrays, broadcasting, vectorized ops.
Build: Implement mean, std, and min-max normalization in pure Python, then in NumPy. Time both on 1M numbers.

**Day 3 — Pandas I** 🖥
Learn: Kaggle Pandas course, lessons 1–3 (creating, indexing, filtering).
Build: Download a crypto OHLCV CSV (CoinGecko export works). Load it, inspect dtypes, handle missing values.

**Day 4 — Pandas II** 🖥
Learn: Kaggle Pandas lessons 4–6 (groupby, merge, sorting).
Build: Aggregate daily prices → weekly stats. Merge two token datasets on date.

**Day 5 — Visualization** 🖥
Learn: Matplotlib/Seaborn basics (Kaggle Data Visualization course, first half).
Build: 4 charts from your dataset — line (price), histogram (returns), box plot, correlation heatmap.

**Day 6 — SQL** 🖥
Learn: SQLBolt lessons 1–12.
Build: Load your dataset into DuckDB or SQLite. Replicate 5 of your Pandas operations in SQL.

**Day 7 — Review + buffer** 🖥
Catch up on anything unfinished. Write a short week-1 recap in your repo README: what you learned, what confused you.

---

# WEEK 2 — Math Intuition + Statistics + Real Data (Days 8–14)
**Goal:** Working intuition for linear algebra and statistics; pulling live data via APIs.

**Day 8 — Linear algebra I** 🖥
Learn: 3Blue1Brown *Essence of Linear Algebra*, ch. 1–4 (vectors, span, transformations).
Build: Vector addition, dot product, and a 2D transformation in NumPy; plot before/after.

**Day 9 — Linear algebra II** 🖥
Learn: 3B1B ch. 5–8 (matrix multiplication as composition, determinants).
Build: Implement matrix multiplication with loops, verify against `np.matmul`.

**Day 10 — Probability** 🖥
Learn: Distributions (normal, binomial), expected value. (Khan Academy or StatQuest videos.)
Build: Simulate 10k coin-flip experiments; plot the distribution of outcomes; compare daily returns of a token to a normal distribution.

**Day 11 — Statistics I** 🖥
Learn: Sampling, Central Limit Theorem, confidence intervals.
Build: Bootstrap a 95% confidence interval for mean daily return of a token.

**Day 12 — Statistics II** 🖥
Learn: Hypothesis testing (t-tests), correlation vs. causation.
Build: t-test comparing return distributions of two tokens; compute and interpret correlations across 5 tokens.

**Day 13 — APIs + data pipelines** 🖥
Learn: REST API basics with `requests`.
Build: Script that pulls live data from CoinGecko or DefiLlama → cleans it → stores to SQLite/parquet. This becomes your reusable data source.

**Day 14 — Review + buffer** 🖥
Catch-up day. Refactor your API script into clean functions. Update README.

---

# WEEK 3 — EDA Project #1 (Days 15–21)
**Goal:** First complete, published analysis — your portfolio piece #1.

**Day 15 — Define + gather** 🖥
Pick ONE question (e.g., "How do stablecoin flows behave around volatility spikes?" or anything from your analyst work). Gather the data with your Day-13 pipeline.

**Day 16 — Clean** 🖥
Handle missing data, outliers, timezone/date alignment. Document every cleaning decision in the notebook.

**Day 17 — Analyze** 🖥
Groupbys, rolling windows, correlations, distributions. Hunt for one non-obvious insight.

**Day 18 — Visualize** 🖥
Build 5–6 polished charts that tell the story. Titles, labels, annotations.

**Day 19 — Write up** 🖥
Turn the notebook into a readable narrative: question → method → findings → limitations. Push to GitHub with a proper README.

**Day 20 — Calculus primer** 🖥
Learn: 3B1B *Essence of Calculus*, ch. 1–4 (derivatives, chain rule). This is prep for gradient descent next week.
Build: Plot a function and its derivative numerically in NumPy.

**Day 21 — Review + publish** 🖥
Final polish on project #1. Optional: post it on LinkedIn/X. Recap week in README.

---

# WEEKS 4–5 — Classical Machine Learning (Days 22–35)
**Goal:** Solid grasp of core ML — regression, classification, trees, evaluation — with scikit-learn fluency. Portfolio piece #2.

**Day 22 — What ML is** 🖥
Learn: Andrew Ng ML Specialization, Course 1 Week 1 (supervised vs. unsupervised, linear regression intuition, cost functions).
Build: Plot a cost function surface for simple linear regression in NumPy.

**Day 23 — Gradient descent** 🖥
Learn: Ng C1W1–W2 (gradient descent).
Build: Implement linear regression with gradient descent from scratch in NumPy. Watch the loss curve fall.

**Day 24 — Multiple features** 🖥
Learn: Ng C1W2 (multiple features, feature scaling, learning rates).
Build: scikit-learn `LinearRegression` on a real dataset (housing or your crypto data). Compare coefficients to your scratch version.

**Day 25 — Classification** 🖥
Learn: Ng C1W3 (logistic regression, decision boundaries).
Build: Logistic regression from scratch on a 2-feature toy dataset; plot the decision boundary.

**Day 26 — Overfitting + regularization** 🖥
Learn: Ng C1W3 (overfitting, L1/L2 regularization).
Build: Fit polynomial models of increasing degree; watch test error diverge from train error. Try Ridge/Lasso.

**Day 27 — The scikit-learn workflow** 🖥
Learn: scikit-learn docs — train/test split, pipelines, cross-validation.
Build: One clean end-to-end pipeline: load → split → preprocess → train → cross-validate.

**Day 28 — Review + first Kaggle submission** ☁️
Catch-up, then: enter Kaggle's Titanic competition and submit *anything*. Score doesn't matter yet.

**Day 29 — Evaluation metrics** 🖥☁️
Learn: Accuracy vs. precision/recall/F1, confusion matrices, ROC-AUC (StatQuest is great here).
Build: Properly evaluate your Titanic model. Understand why accuracy alone misleads.

**Day 30 — Trees + random forests** 🖥
Learn: Decision trees, ensembles, random forests (StatQuest or Ng C2W4).
Build: Random forest on Titanic or your crypto data; inspect feature importances.

**Day 31 — Gradient boosting** 🖥☁️
Learn: Gradient boosting concept; XGBoost/LightGBM basics.
Build: Boost your Kaggle score with XGBoost + basic hyperparameter tuning.

**Day 32 — Feature engineering** 🖥
Learn: Kaggle Feature Engineering micro-course (skim).
Build: Engineer 5 new features (lags, rolling stats, ratios) on your data; measure the lift honestly with cross-validation.

**Day 33 — Unsupervised learning** 🖥
Learn: k-means clustering, PCA (Ng Course 3 or StatQuest).
Build: Cluster tokens by return/volatility behavior; reduce to 2D with PCA and plot the clusters.

**Day 34 — ML Project #2, part 1** 🖥
Define + build: e.g., predict next-day price direction (classification), or anomaly detection on protocol TVL. Set up an honest evaluation (time-based split — no leakage!).

**Day 35 — ML Project #2, part 2 + review** 🖥
Finish, write up findings *including what didn't work*, push to GitHub. Recap weeks 4–5.

---

# WEEKS 6–7.5 — Deep Learning + LLM Internals (Days 36–52)
**Goal:** Build and train neural networks — including a GPT — from scratch. This is where hybrid mode kicks in.

**Day 36 — Neural network intuition** 🖥
Learn: 3B1B Neural Networks series, videos 1–2.
Build: Compute a forward pass by hand (on paper, then NumPy) for a 2-2-1 network.

**Day 37 — Backprop I (micrograd)** 🖥
Learn: Karpathy *Zero to Hero* video 1 (micrograd), first half. Code along — don't just watch.
Build: Your own `Value` class with backward().

**Day 38 — Backprop II** 🖥
Learn: micrograd, second half.
Build: Finish micrograd; train a tiny net on a toy dataset with your own engine.

**Day 39 — PyTorch basics** 🖥
Learn: PyTorch tensors, autograd, and the MPS device (`torch.device("mps")`).
Build: Rebuild your micrograd network in PyTorch; verify the gradients match.

**Day 40 — Training loops** 🖥
Learn: PyTorch training loop anatomy — DataLoader, optimizer, loss.
Build: Train a classifier on FashionMNIST locally on MPS. Note the wall-clock time.

**Day 41 — Language modeling begins** 🖥
Learn: Karpathy makemore part 1 (bigram model).
Build: Code along; generate names from your bigram model.

**Day 42 — Review + buffer** 🖥
Catch-up day. Write a plain-English explanation of backpropagation in your README — if you can't explain it, revisit Day 37.

**Day 43 — MLP language model** 🖥
Learn: makemore part 2 (MLP).
Build: Code along; compare loss vs. the bigram model.

**Day 44 — Training dynamics** 🖥
Learn: makemore part 3 (activations, batch norm) — skim is fine; absorb the diagnostics mindset.
Build: Reproduce 2–3 of the diagnostic plots on your own model.

**Day 45 — Embeddings** 🖥
Learn: What embeddings are; how the makemore MLP learns them.
Build: Extract and visualize your model's learned character embeddings in 2D.

**Day 46 — Attention** 🖥
Learn: Jay Alammar's *Illustrated Transformer* + 3B1B attention video.
Build: Hand-compute attention for a 3-token sequence in NumPy.

**Day 47 — Build GPT, part 1** 🖥
Learn: Karpathy *"Let's build GPT"*, first half.
Build: Code along — data loading, self-attention head, on tiny Shakespeare.

**Day 48 — Build GPT, part 2** 🖥☁️
Learn: Finish *"Let's build GPT"*.
Build: Train your char-level GPT locally on MPS. **Hybrid moment:** run the same training on a free Colab T4 and compare speed — now you viscerally know when cloud is worth it.

**Day 49 — Your own GPT** 🖥☁️
Build: Retrain your GPT on a custom corpus (your blog posts, a book, code). Generate samples. Local if small, Colab if you scale it up.

**Day 50 — Read the paper** 🖥
Learn: Read *"Attention Is All You Need"* — it will actually make sense now.
Build: Annotated notes mapping each paper section to the code you wrote.

**Day 51 — Tokenizers** 🖥
Learn: Karpathy's tokenizer video or HF course tokenizer chapter.
Build: Train a tiny BPE tokenizer on your corpus; inspect weird token splits.

**Day 52 — Review + explainer** 🖥
Buffer day, then: write "How a transformer works" in your own words (500–800 words). This is portfolio + comprehension test in one.

---

# WEEK 8+ — Applied LLMs + Capstone (Days 53–60)
**Goal:** Use the ecosystem like a practitioner — local models, RAG, your first real cloud fine-tune.

**Day 53 — Hugging Face ecosystem** 🖥
Learn: HF Course ch. 1–2 (pipelines, transformers library).
Build: Run 3 different tasks (sentiment, summarization, generation) with small models locally. Try MLX or Ollama for comparison.

**Day 54 — Embeddings + vector search** 🖥
Learn: Sentence embeddings, cosine similarity, why vector search works.
Build: Embed 50+ documents (your own notes/posts), implement similarity search, sanity-check the results.

**Day 55 — RAG, part 1** 🖥
Learn: RAG architecture (retrieval → context injection → generation).
Build: Minimal RAG over your own notes using a local Ollama model + your Day-54 embeddings. No frameworks yet — raw Python, so you understand every step.

**Day 56 — RAG, part 2** 🖥
Build: Improve chunking strategy; write 10 evaluation questions with known answers; measure how often your RAG gets them right.

**Day 57 — Fine-tuning** ☁️
Learn: LoRA/parameter-efficient fine-tuning concept.
Build: **First real cloud training run** — fine-tune a small model (1–3B) with LoRA on Colab's GPU using a small dataset.

**Day 58 — Evaluate the fine-tune** 🖥☁️
Build: Compare fine-tuned vs. base model on held-out examples. Document cost, time, and what you'd do differently.

**Day 59 — Capstone polish** 🖥
Pick your strongest project (likely the RAG app or your GPT). Clean the repo, write a thorough README with architecture diagram, results, limitations.

**Day 60 — Retrospective + next 60 days** 🖥
Write an honest retro: what stuck, what didn't. Draft your next-60-day plan — the natural continuation is the research track (pick one recent paper with public code, reproduce it, change one variable). Celebrate. You went from zero to training transformers in 60 days.

---

## Rules for Staying on Track

1. **Build every single day**, even 30 minutes. The "Build" task matters more than the "Learn" task.
2. **Code along, never just watch.** Pause videos constantly.
3. **Behind schedule? Use buffer days** (7, 14, 21, 28, 42, 52). Never skip the projects to catch up on videos — skip videos to protect projects.
4. **Push to GitHub daily.** The commit streak is your accountability system.
5. **When stuck >45 min**, ask an LLM to explain — then re-implement without looking.
6. **Local first, cloud when it hurts.** If a training run exceeds ~30 min on MPS or a library demands CUDA, move to Colab/Kaggle.

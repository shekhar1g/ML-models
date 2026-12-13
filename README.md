# ML Algorithms Playground

An interactive, in-browser companion to **"Machine Learning Algorithms: A Working Reference"** by Shekhar Gupta.

- **Business case advisor**: describe your problem in plain words (or answer a short questionnaire) and get ranked algorithm recommendations with reasons, trade-offs, a build plan, success metrics, data requirements and pitfalls. Export the result as Markdown or PDF, or share a link.
- **20 live demos**: Linear and Logistic Regression, Decision Trees, SVM, KNN, PCA, Random Forest, K-Means, Naive Bayes, Gradient Boosting, Neural Networks, Hierarchical Clustering, Ridge/Lasso/Elastic Net, Reinforcement Learning, Association Rules, Time Series, Isolation Forest, DBSCAN, Gaussian Mixture Models, One-Class SVM and LOF.
- Each algorithm page has the explanation from the reference, things to try, when to use it, what to watch out for and example use cases. Visitors can click to add points, change parameters, or paste their own CSV data.
- Everything runs client-side in one file. No build step, no backend, no dependencies, and no data leaves the browser.

## Host it on GitHub Pages (about 2 minutes)

1. Create a new GitHub repository (for example `ml-playground`).
2. Upload `index.html` and `README.md` to the root of the repository.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute your site is live at `https://<your-username>.github.io/ml-playground/`.

You can also just double-click `index.html` to run it locally.

## How the advisor works

It is a transparent rules-based scorer, not a black box. It reads your description for the goal (predict a number or a category, find groups, forecast, spot anomalies and so on), data type, size, labels, explainability needs, stakes and real-time needs. It scores each candidate algorithm against those constraints using a rating table (interpretability, small-data and large-data behaviour, unstructured-data support, accuracy, ease and speed). All the rules are in plain JavaScript near the top of the "business-case advisor" section of `index.html` (`PROF`, `PRIM`, `SEC`, `BIZ`, `KW`), so you can tune them.

## Limitations

These limitations are also shown inside the app on the **About and limitations** page (linked from the header and sidebar), because GitHub Pages shows visitors `index.html`, not this README.

**Purpose and accuracy**
- Educational tool. The demos use small synthetic 2-D datasets to show how each method behaves. They are not benchmarks of how a method will perform on your real data.
- The healthcare and symptom-checker examples use toy data. Nothing here is medical advice, and the advisor is not a clinical, legal or financial determination. For high-stakes use, validate on your own data with qualified people.

**Business case advisor**
- It is a rules-and-keywords scorer, not an AI model and not a statistical benchmark. It reads English only and can misread unusual phrasing, so check the "What I understood" chips and the dropdowns before trusting the result.
- Scores show relative fit between algorithms for the stated constraints. They do not predict accuracy on your data.
- The ratings behind the scores (interpretability, small-data and large-data behaviour and so on) are general rules of thumb and are not tuned to any specific industry.
- It covers the 20 algorithms in the reference. It does not recommend other methods (for example specialised forecasting libraries, causal inference or LLM-based approaches), and it does not say when a simple rule or report would solve the problem without ML.

**Demos**
- Not implemented in the demos: ARIMA, Prophet, HDBSCAN, t-SNE and UMAP. They are described in the text only. The time-series demo uses Holt-Winters and a trend-plus-seasonality regression, and the DBSCAN page notes HDBSCAN is not included.
- The neural network is a small fully-connected network trained on 2-D data. Convolutional networks, recurrent networks and transformers are not demonstrated. The reinforcement learning demo is tabular Q-learning on a small grid.
- Pasted CSV data is limited to two numeric columns (x, y) plus an optional label, and is rescaled to fit the plot. The demos are not meant for real datasets with many columns.
- Hierarchical clustering uses only the first 120 points. SVM and One-Class SVM slow down beyond a few hundred points because they scale quadratically.
- Demos start from freshly randomised data and initialisations on each load, so numbers differ slightly between visits. Nothing is saved when you close the page. The URL keeps only the advisor inputs.

**Compatibility**
- Automated checks ran in desktop Chromium (including a 390 px phone-width layout). I have not tested Safari, Firefox or real mobile devices, but the page uses standard HTML, CSS and JavaScript with no libraries.
- "Print / save as PDF" opens your browser's print dialog. Copy buttons need a secure context (GitHub Pages is HTTPS, and a local file also works through a fallback).

**Content**
- Algorithm descriptions, use cases and healthcare examples are taken from the reference PDF. The PDF's original figures and layout are not reproduced.
- The only external link is the GitHub link to this repository (header, footer and About page). The page loads no external scripts, fonts or images, so it also works offline.

## Quality checks run

- All 715 internal links across the 24 pages were followed: none broken, all 24 sidebar items load, and there are no failed requests or JavaScript errors.
- All 20 demos were stress-tested with sliders, dropdowns and buttons at every setting. 1,920 advisor input combinations produced no errors.
- Nine example business cases and one free-text case return sensible rankings.

## Customising

Everything is in `index.html`: the content for each algorithm is in the `A(...)` calls, the demos are in the `DEMOS` object and the page styles are CSS variables at the top (light and dark mode are automatic).

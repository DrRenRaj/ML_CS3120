# CS 3120 Introduction to Machine Learning: house style

This repo is a GitBook textbook (see `gitbook-docs.yaml`). The co-author agent is **Mashi** (`.claude/agents/mashi.md`).

## Chapter template (keep these headings, in this order)

```
# N. Chapter Title
## Learning objectives        3–5 bullets, each starting with a measurable verb
## Core concepts              ### subsections; roughly 2,000–3,500 words in total
## Worked example             Colab badge + walkthrough that mirrors the notebook
## Check your understanding   3–5 short questions; answers in a collapsed <details> block
## Exercises                  3–6 tasks: conceptual -> coding -> extension (mark ★ for challenge)
## Further reading            2–5 verified links, each with one sentence on why it's worth reading
```

Add a `{% hint style="info" %}` **Key takeaways** box at the end of Core concepts.

## Writing

- Use second person ("you") and active voice. Keep paragraphs short. Teach intuition, then math, then code.
- Bold a term the first time it appears, define it in that sentence, and add it to `book/appendix/glossary.md`.
- Introduce each concept with one running example per chapter (a dataset or scenario the reader can picture).
- Use American English and sentence-case headings.

## GitBook syntax

- Math: `$$x^2$$` inline, and a `$$ ... $$` block on its own lines for display math. Define every symbol right after the equation.
- Callouts: `{% hint style="info|success|warning|danger" %} ... {% endhint %}`.
- Images: `![Descriptive alt text](images/file-name.png)`. Use lowercase-kebab file names and keep the figure scripts in `code/figures/`.
- Code blocks: fenced with a language tag (` ```python `). Keep in-text snippets under about 15 lines and put the full code in the notebook.
- Links between chapters: relative paths, e.g. `[Chapter 6](../06-model-evaluation/README.md)`.

## Code and notebooks

- Python 3, using only what is in `code/requirements.txt` (numpy, pandas, matplotlib, seaborn, scikit-learn). Ask before adding a package.
- Use `random_state=42` / `np.random.seed(42)` wherever randomness is involved.
- Notebooks must run top to bottom in a fresh Colab with no manual steps. Load data from scikit-learn/seaborn or from the raw GitHub URL of `code/datasets/`.
- Notebook sections: badge → setup/imports → 1. Load → 2. Explore → 3. Model → 4. Evaluate → Try it yourself.
- Plots: give every plot a title and axis labels with units, use colorblind-safe palettes (e.g. seaborn `colorblind`), and save at 150 dpi.

## Placeholders

- `<!-- TODO: ... -->` marks work Mashi still has to do.
- `<!-- INSTRUCTOR: ... -->` marks a decision only the instructor can make (dates, points, policy, Canvas).

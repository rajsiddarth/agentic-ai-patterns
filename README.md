# Reflection pattern agents

LLM workflows that check their own work. Each notebook generates a first attempt, runs it, reviews the real result, and then produces an improved version. This is the **reflection pattern** from agentic AI, applied here to two tasks:

| Notebook | Task | What the agent reflects on |
|---|---|---|
| [Reflective Agent for Data visualization](Reflective%20Agent%20for%20Data%20visualization.ipynb) | Turn a plain-English request into a chart | The rendered chart image and its code |
| [SQL generation (`M2_UGL_2.ipynb`)](M2_UGL_2.ipynb) | Turn a plain-English question into a SQL query | The query and the results it returned |

## The pattern

1. **Generate (V1):** an LLM writes code or SQL from a plain-English request.
2. **Execute:** V1 is run to get a real output.
3. **Reflect:** an LLM reviews V1 and its output, then returns feedback and a revised version.
4. **Execute (V2):** the revised version is run to get the final result.

## 1. Data visualization

Request:

> Create a plot comparing Q1 coffee sales in 2024 and 2025 using the data in coffee_sales.csv.

In the saved end-to-end run:

- **V1** was a vertical grouped bar chart. The reflection step found that the long coffee names overlapped and the default order made comparison harder.
- **V2** is a horizontal grouped bar chart, sorted by combined sales, written to address that feedback.

Run it end to end with `run_workflow(...)`.

## 2. SQL generation

Question:

> Which color of product has the highest total sales?

The database stores sales as negative quantities, which the first query missed. The notebook compares two ways of reflecting on it:

| Step | Answer | Total sales |
|---|---|---|
| V1 query | blue | -190,571.46 |
| Reflection on the SQL text only | blue (query judged correct, left unchanged) | -190,571.46 |
| Reflection on the SQL **and its output** | **white** | **358,315.09** |

Seeing the negative total let the model find the sign error. Correcting it changed the answer itself, not just the sign.

Run it end to end with `run_sql_workflow(...)`.

## Models

| Notebook | Generation | Reflection |
|---|---|---|
| Data visualization | `gpt-4o-mini` | `gpt-6-luna` |
| SQL generation | `openai:gpt-4.1` | `openai:gpt-4.1` |

Both workflows take the model names as parameters, so you can try others. Results vary between runs.

## Running the notebooks

You can read both notebooks with their saved outputs on GitHub without running anything.

To run them, you need supporting files from the original course labs that are **not included in this repository**:

| Notebook | Files needed | Main packages |
|---|---|---|
| Data visualization | its `utils.py`, `coffee_sales.csv` | `pandas`, `matplotlib` |
| SQL generation | its `utils.py` (which also creates `products.db`) | `pandas`, `tabulate`, `python-dotenv`, `aisuite` |

Each notebook expects its own lab's `utils.py`, so run them in separate folders. You will also need Jupyter, Python 3 (both were saved with 3.11), any other packages `utils.py` imports, and an API key for each model provider you use.

> **Note:** these workflows execute LLM-generated Python and SQL. Run them in an isolated environment, and don't point them at a database you care about.

## Credits

Based on the Module 2 ungraded labs from DeepLearning.AI's **Agentic AI** course, taught by Andrew Ng.

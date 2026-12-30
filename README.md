# Agentic AI patterns

Hands-on notebooks showing design patterns for LLM agents. Each one includes its saved outputs, so you can follow along on GitHub without running anything.

| Pattern | Notebook | What the agent does |
|---|---|---|
| Reflection | [Reflective Agent for Data visualization](Reflective%20Agent%20for%20Data%20visualization.ipynb) | Creates a chart, critiques the image, and redraws it |
| Reflection | [SQL generation (`M2_UGL_2.ipynb`)](M2_UGL_2.ipynb) | Writes a SQL query, checks its results, and corrects it |
| Tool use | [Turning functions into tools (`M3_UGL_1.ipynb`)](M3_UGL_1.ipynb) | Chooses and calls Python functions to complete a request |

## Reflection

The agent checks its own work before giving a final answer:

1. **Generate (V1):** an LLM writes code or SQL from a plain-English request.
2. **Execute:** V1 is run to get a real output.
3. **Reflect:** an LLM reviews V1 and its output, then returns feedback and a revised version.
4. **Execute (V2):** the revised version is run to get the final result.

### Data visualization

Request:

> Create a plot comparing Q1 coffee sales in 2024 and 2025 using the data in coffee_sales.csv.

In the saved end-to-end run:

- **V1** was a vertical grouped bar chart. The reflection step found that the long coffee names overlapped and the default order made comparison harder.
- **V2** is a horizontal grouped bar chart, sorted by combined sales, written to address that feedback.

Run it end to end with `run_workflow(...)`.

### SQL generation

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

## Tool use

The agent is given Python functions and decides which to call, with what arguments, and in what order. The notebook shows two ways to set this up with [`aisuite`](https://github.com/andrewyng/aisuite):

- **Automatic:** pass the functions directly, and `aisuite` builds the tool definitions from their docstrings and runs the calls.
- **Manual:** write the tool schema yourself, run the requested function, and send the result back to the model.

| Tool | What it does |
|---|---|
| `get_current_time` | Returns the current time |
| `get_weather_from_ip` | Gets local temperatures, using your IP address to find your location |
| `write_txt_file` | Writes a text file, overwriting any existing one |
| `generate_qr_code` | Creates a QR code with an embedded image |

In the final example, one prompt asks for a QR code and a note with the current weather. In the saved run, the model called:

`generate_qr_code` → `get_weather_from_ip` → `write_txt_file`

It fetched the weather before writing the note that needed it.

## Models

| Notebook | Models used |
|---|---|
| Data visualization | `gpt-4o-mini` (generation), `gpt-6-luna` (reflection) |
| SQL generation | `gpt-4.1` (generation and reflection) |
| Turning functions into tools | `gpt-4o` (first examples), `gpt-6-luna` (multiple tools) |

You can swap in other models. Results vary between runs.

## Running the notebooks

You need supporting files from the original course labs that are **not included in this repository**:

| Notebook | Files needed | Main packages |
|---|---|---|
| Data visualization | its `utils.py`, `coffee_sales.csv` | `pandas`, `matplotlib` |
| SQL generation | its `utils.py` (which also creates `products.db`) | `pandas`, `tabulate`, `python-dotenv`, `aisuite` |
| Turning functions into tools | `display_functions.py`, `dl_logo.jpg` | `aisuite`, `python-dotenv`, `requests`, `qrcode`, `pillow` |

The first two notebooks each expect their own lab's `utils.py`, so run them in separate folders. You will also need Jupyter, Python 3 (all were saved with 3.11), any other packages the helper files import, and an API key for each model provider you use.

> **Note:** these notebooks run LLM-generated Python and SQL, and let a model write files and call web services. Run them in an isolated environment, and don't point them at a database you care about. The weather tool sends your IP address to ipinfo.io and your approximate location to Open-Meteo.

## Credits

Based on ungraded labs from Modules 2 and 3 of DeepLearning.AI's **Agentic AI** course, taught by Andrew Ng.

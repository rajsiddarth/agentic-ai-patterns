# Agentic AI patterns

Hands-on notebooks showing design patterns for LLM agents. Each one includes its saved outputs, so you can follow along on GitHub without running anything.

| Pattern | Notebook | What the agent does |
|---|---|---|
| Reflection | [Data visualization](01-reflection-data-visualization.ipynb) | Creates a chart, critiques the image, and redraws it |
| Reflection | [SQL generation](02-reflection-sql-generation.ipynb) | Writes a SQL query, checks its results, and corrects it |
| Tool use | [Turning functions into tools](03-tool-use-python-functions.ipynb) | Chooses and calls Python functions to complete a request |
| Tool use | [Email assistant](04-tool-use-email-assistant.ipynb) | Searches, sends, and deletes emails in a simulated inbox |
| Tool use + reflection | [Research agent](05-tool-use-and-reflection-research-agent.ipynb) | Searches for sources, drafts a report, reviews it, and formats it as HTML |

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

The agent is given Python functions and decides which to call, with what arguments, and in what order.

### Turning functions into tools

The notebook shows two ways to give a model tools with [`aisuite`](https://github.com/andrewyng/aisuite):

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

### Email assistant

The agent manages a simulated inbox, so no real emails are sent. In the saved run:

| Request | Tools called |
|---|---|
| Check for unread emails from the boss, mark them as read, and send a polite follow-up | `search_unread_from_sender` → `mark_email_as_read` → `send_email` |
| Delete Alice's email, **without** the `delete_email` tool | `search_emails`, then the agent said it couldn't delete emails |
| Delete Alice's email, **with** the `delete_email` tool | `search_emails` → `delete_email` |

The tools you provide set the limits of what the agent can do. The prompt also tells it never to ask for confirmation, which is fine for a test inbox but risky with a real one.

## Combining tool use and reflection

### Research agent

This notebook chains both patterns into one pipeline:

1. **Research:** the model calls arXiv and Tavily web search, then drafts a report.
2. **Reflect:** a second call reviews the draft's strengths, limitations, suggestions, and opportunities, then rewrites it.
3. **Publish:** a third call converts the report to HTML.

> **Note:** the saved outputs are from an earlier version of the code, where search results and report text weren't passed between steps, so the saved report is generic. The code has since been fixed; re-run the notebook to see updated results.

## Models

| Notebook | Models used |
|---|---|
| Data visualization | `gpt-4o-mini` (generation), `gpt-6-luna` (reflection) |
| SQL generation | `gpt-4.1` (generation and reflection) |
| Turning functions into tools | `gpt-4o` (first examples), `gpt-6-luna` (multiple tools) |
| Email assistant | `gpt-4.1` (follow-up example), `gpt-6-luna` (delete examples) |
| Research agent | `gpt-4o` (research and HTML), `gpt-4o-mini` (reflection) |

You can swap in other models. Results vary between runs.

## Supporting files

Helper modules are in [`supporting_files/`](supporting_files):

| File | Used by | Purpose |
|---|---|---|
| `display_functions.py` | Notebooks 03 and 04 | Shows each tool call and response in a readable format |
| `email_tools.py` | Notebook 04 | The email functions given to the agent |
| `utils.py` | Notebook 04 only | Display helpers and tests for the email service |

Notebooks 01 and 02 import a **different** `utils.py` from their own labs. The one here won't work for them.

## Running the notebooks

Start Jupyter from the repository root with the helper folder on Python's path, so that the imports work:

```bash
PYTHONPATH=supporting_files jupyter lab
```

Some files from the original course labs are **not included in this repository**:

| Notebook | Still needed | Main packages |
|---|---|---|
| 01 Data visualization | its own `utils.py`, `coffee_sales.csv` | `pandas`, `matplotlib` |
| 02 SQL generation | its own `utils.py` (which also creates `products.db`) | `pandas`, `tabulate`, `python-dotenv`, `aisuite` |
| 03 Turning functions into tools | `dl_logo.jpg` (for the QR code examples) | `aisuite`, `python-dotenv`, `requests`, `qrcode`, `pillow` |
| 04 Email assistant | the simulated email server, with its address set as `M3_EMAIL_SERVER_API_URL` | `aisuite`, `python-dotenv`, `requests`, `pandas` |
| 05 Research agent | `research_tools.py`, `unittests.py`, and a Tavily API key | `openai`, `python-dotenv` |

Run notebooks 01 and 02 in separate folders, each with its own `utils.py`. You will also need Jupyter, Python 3 (all were saved with 3.11), and an API key for each model provider you use. Keep keys in a local `.env` file and don't commit it.

> **Note:** these notebooks run LLM-generated Python and SQL, and let a model write files and call web services. Run them in an isolated environment, and don't point them at a database you care about. The weather tool sends your IP address to ipinfo.io and your approximate location to Open-Meteo.

## Credits

Based on labs from Modules 2 and 3 of DeepLearning.AI's **Agentic AI** course, taught by Andrew Ng.

# LLM SQL Evaluation

An execution-based benchmark for comparing LLMs on text-to-SQL questions over an IPL cricket database.

The project asks each model to generate SQLite SQL, executes every query against the included `ipl_2021_2024.db`, and compares the returned data with 20 hand-authored reference answers. It is designed to test SQL reasoning on aggregates, ratios, thresholds, self joins, null handling, wickets, and other cricket-specific edge cases.

## Benchmark Summary

The checked-in `llm-sql-eval-main/eval_results.csv` contains results for 20 questions across five models.

| Model | Execution accuracy |
|---|---:|
| Grok 4.5 | 18/20 (90.0%) |
| Claude Sonnet 5 | 17/20 (85.0%) |
| GPT-5.6 Terra | 16/20 (80.0%) |
| MiniMax M3 | 13/20 (65.0%) |
| Kimi K3 | 11/20 (55.0%) |

These scores are stored benchmark results, not live results. Run the evaluation again to measure the current behavior of the configured models.

## How It Works

1. `make_golden_dataset.py` runs the 20 SQL answers in `golden_dataset_generator.py` against SQLite.
2. It writes questions, expected SQL, and JSON-serialized result sets to `golden_dataset.csv`.
3. `main.py` sends each question and `schema.sql` to every model configured in `model_openrouter_slug.py`.
4. The generated SQL is cleaned, executed against `ipl_2021_2024.db`, and evaluated in `evaluator.py`.
5. Per-question details and scores are written to `eval_results.csv`.

`evaluator.py` compares values rather than SQL text. It normalizes numeric values, ignores column names, ignores row order unless a question is marked order-sensitive, and permits a one-column difference for answers that return an extra count or omit one.

## Repository Layout

```text
llm-sql-eval-main/
├── main.py                        # Multi-model evaluation entry point
├── evaluator.py                   # Result-set comparison logic
├── model_openrouter_slug.py       # OpenRouter model names and slugs
├── golden_dataset_generator.py    # 20 hard text-to-SQL questions and gold SQL
├── make_golden_dataset.py         # Builds the golden CSV from the gold SQL
├── golden_dataset.csv             # Questions and serialized gold results
├── db.py                          # Builds the SQLite database from Kaggle CSV files
├── schema_extractor.py            # Extracts and optionally renames the database schema
├── schema.sql                     # SQLite schema used in model prompts
├── ipl_2021_2024.db               # Included IPL SQLite database
├── eval_results.csv               # Stored per-model, per-question results
└── first_test.py                  # Minimal single-model smoke test
```

## Requirements

- Python 3.10 or newer
- An OpenRouter API key
- Python packages:

```text
langchain-openrouter
langchain-core
python-dotenv
pandas
```

Install the dependencies from the project directory:

```bash
cd llm-sql-eval-main
python -m pip install langchain-openrouter langchain-core python-dotenv pandas
```

## Configuration

Create a `.env` file in `llm-sql-eval-main/`:

```dotenv
OPENROUTER_API_KEY=sk-or-...
```

The model slugs are maintained in `model_openrouter_slug.py`. Update or extend `MODELS` to evaluate a different set of OpenRouter models.

## Running the Evaluation

Run commands from `llm-sql-eval-main/` because the scripts use repository-relative paths:

```bash
cd llm-sql-eval-main

# Optional: rebuild the 20-question golden dataset
python make_golden_dataset.py

# Run all configured models and save detailed results
python main.py
```

The run prints a per-question pass/fail log and final scoreboard, then replaces `eval_results.csv`.

To test one model with one question before running the full benchmark:

```bash
python first_test.py
```

Update `MODEL` and `question` in `first_test.py` before using it.

## Rebuilding the Database

`ipl_2021_2024.db` is included, so database rebuilding is optional. To rebuild it from the Kaggle IPL dataset:

1. Download `matches.csv` and `deliveries.csv`.
2. Place them in `llm-sql-eval-main/data/`.
3. Run:

```bash
python db.py
python schema_extractor.py
```

## Data and Output Notes

- The database contains matches and deliveries from the 2021–2024 IPL seasons.
- The golden set has 8 hard questions and 12 brutal questions.
- `golden_dataset.csv` stores reference data as JSON inside each row.
- `eval_results.csv` stores the model, question ID, difficulty, correctness, reason, and generated SQL.

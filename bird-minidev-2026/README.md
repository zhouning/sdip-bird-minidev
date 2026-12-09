# SDIP + qwen4-max — BIRD Mini-Dev (2026 update) Results (PostgreSQL)

## System Details

- **System:** Spatial Data Intelligent Platform (SDIP, 空间数据智能平台)
- **Organization:** Beijing Freedo Technology Co., Ltd. (北京飞渡科技股份有限公司, Freedo)
- **Models:**
  - SQL writing, metric picking and answer writing: Qwen4-Max via Alibaba Cloud Model Studio, low thinking (thinking budget 1,024 tokens), temperature 0.
  - Small steps (follow-up rewriting, concept selection): DeepSeek V4.1 Flash, thinking disabled, temperature 0.
- **Method:** Ontology-grounded text-to-SQL. The question is answered through the platform's semantic layer (one concept per table, bound attributes, declared join keys). A read-only SQL gateway validates and rewrites the generated SQL deterministically before it runs, and reports post-execution checks back to the model.

## Results

- **Split:** Mini-Dev 2026 update (500 tasks, PostgreSQL), released 2026-10-28.
- **Execution Accuracy (EX): 78.60%**, the mean of two independent generation runs with the identical configuration, each scored with the official `evaluation_ex.py` (default `--meta_time_out 30.0`) against the 2026 gold set:
  - Run 1 (2026-12-09, submitted as `predict_mini_dev_2026_PostgreSQL.json`): **79.00**. Two scorings of this file gave 79.20 and 79.00; one challenging question finishes close to the 30 s timeout. We use the lower value.
  - Run 2 (2026-12-09, `predict_mini_dev_2026_PostgreSQL_run2.json`): **78.20**, the same in both scorings.
  - We report the mean rather than the better run. Answers to individual questions vary between runs (see "Answer stability" below).
- **Oracle Knowledge:** Yes. BIRD's evidence hint is included in the input.

| Difficulty (2026 labels) | Run 1 | Run 2 | Mean | Tasks |
|---|---|---|---|---|
| Simple | 75.00% | 75.00% | 75.00% | 8 |
| Moderate | 84.38% | 78.12% | 81.25% | 32 |
| Challenging | 78.70% | 78.26% | 78.48% | 460 |
| **Total** | **79.00%** | **78.20%** | **78.60%** | 500 |

**Where the points go.** In each run:

- 498 of 500 positions have a predicted SQL. Run 1: 2 questions declined by the platform. Run 2: 1 declined, and 1 query that timed out on our side when re-executed for the submission. All are scored as wrong.
- Our internal checker, which compares result sets with numbers rounded to 6 significant digits, counts 412 (run 1) and 409 (run 2) correct. The official script compares rows exactly, so 17 (run 1) and 18 (run 2) numerically correct answers are scored wrong because of `numeric` versus `float` types or the last digits of a float (for example `Decimal('0.8000000000000000')` versus `0.7999999999999972`). We did not change any prediction to match the gold types.

**Earlier result.** The first version of this report (2026-12-08) gave 77.40 (two runs: 77.40 and 77.60). Its files are kept in `results/2026-12-08/`. The changes since then are listed under "What we used during development".

## Same model without the platform

To show what the platform adds, we ran the same model on its own with BIRD's official fixed baseline prompt (`baseline_inference/mini_dev_postgresql.jsonl` of the 2026 release, each row's `prompt` sent unchanged, last ```sql block taken as the answer). Model settings are the ones the platform uses: Qwen4-Max, low thinking (budget 1,024 tokens), temperature 0. Two runs on 2026-12-09, scored with the official script (default timeout):

| Difficulty | Qwen4-Max alone (run 1 / run 2 / mean) | SDIP + Qwen4-Max (mean) |
|---|---|---|
| Simple (8) | 75.00 / 62.50 / 68.75 | 75.00 |
| Moderate (32) | 71.88 / 68.75 / 70.31 | 81.25 |
| Challenging (460) | 58.26 / 58.04 / 58.15 | 78.48 |
| **Total (500)** | **59.40 / 58.80 / 59.10** | **78.60** |

- Run 1 scored 59.60 and 59.40 in two scorings; we use the lower value. Run 2 scored 58.80 both times.
- With the platform the same model scores about 19.5 points higher; almost all of the gain is on challenging questions. The cost is time: median response 7.2 s for the model alone versus 15.8–17.6 s through the platform.
- These baseline runs use low thinking to match the platform's setting, so they are not directly comparable with baseline rows on the leaderboard, which may use other reasoning settings.
- Files: `results/qwen4-max-bare/`.

## Method

**Per question.** The question is sent to the platform's agent as `BIRD Mini-Dev <db_id> 库：<question> 提示：<evidence>`. The agent's first step is deterministic: it calls the semantic-layer answer tool with the original wording. Inside that tool:

1. **Domain and concept selection.** The database named in the question fixes the business domain. The small model picks up to 4 candidate concepts from that domain's concept list; the platform adds directly joinable tables from the declared relations, up to 8 tables.
2. **Concept description (no LLM).** Each candidate comes with its definition, its attributes (type, name, BIRD's column and value descriptions), complete value lists for low-cardinality columns, declared join keys, and facts measured from the data:
   - value range of numeric columns, and how many rows are null or empty strings;
   - measured cardinality of each join and how many rows find no match;
   - reviewed value notes (format, how missing values are written, units, list-valued columns), proposed from data profiling and approved through the platform's two-person review.
3. **SQL writing (1 to 3 LLM calls).** The model writes PostgreSQL against concepts and attributes, and the gateway runs it. A new round happens only when:
   - the gateway rejects the query (the reasons go back to the model);
   - a number in the question is missing from the SQL;
   - a filtered query returns 0 rows;
   - a post-execution check fires (once each): an aggregate over a one-to-many join counts the "one" side repeatedly (fan-out); a grouped result has fewer groups than the grouping table has under its own conditions (groups with zero matches were dropped); or the query compares a column with the empty string `''` while that column also holds values made only of whitespace. These checks report facts only; the model decides from the question whether to change the query.

   There are at most 3 rounds and a 600 s budget. If the last round is rejected by the gateway, the platform answers with the most recent round that did return rows instead of declining. One candidate per question: no voting, no self-consistency, no fine-tuning, and the few-shot retriever is off.

**SQL gateway (deterministic, no LLM).** One SELECT only; tables must be concepts, columns must be bound attributes, joins between concept tables must use declared keys, functions must be on an allow-list, and identifiers that collide with SQL keywords are quoted. Set-returning functions are allowed only when they expand the query's own input data (for example splitting a list-valued column with `unnest` or `regexp_split_to_table`); generators such as `generate_series` are rejected. It checks the schema fingerprint, then runs the query read-only with a 90 s statement timeout and a 5,000-row limit (a truncated result counts as wrong).

**Submission SQL.** The platform runs on a view layer with snake_case names. Each predicted SQL was rewritten back to the official names, and every rewritten query was re-executed on the official database to confirm it returns the same rows as the original.

**Run conditions.** 2026-12-09, two passes, 6 questions in flight at once. Accuracy is unaffected by concurrency; response time under that load was median 17.6 s / 90th percentile 28.9 s (run 1) and 15.8 s / 30.3 s (run 2).

## What we used during development (please read)

This is a **development** number, not a held-out one.

1. **We improved the platform on this same set.** Between 2026-12-05 and 2026-12-09 we ran these 500 questions (and a 265-question subset) repeatedly, analysed the misses, and added general platform capabilities: the measured data facts in step 2, identity keys, the fan-out and dropped-group checks in step 3, and (after the 2026-12-08 version of this report) the whitespace check, the fallback to the last round that returned rows, and allowing list-splitting functions in the gateway. Each later addition was first measured offline on the model SQL of earlier runs, using only the SQL and the data (not the questions or the gold), and we kept it only if a criterion written down beforehand was met. Two other candidate checks (count versus distinct count, exact versus substring literal matches) were measured the same way and dropped because they would have fixed almost nothing. We did not add per-question rules, and no prediction was edited by hand. Our own full runs with the same model went from 74.2% (2026-12-06) to 81.2% (2026-12-08) and 82.4% / 82.0% (2026-12-09) on our internal checker.
2. **The semantic layer was built from the schema and BIRD's own descriptions.** Concepts and attributes come from the database schema and the `database_description` CSVs; join cardinalities and data facts are measured from the data. Value notes were proposed from data profiling and approved in the platform's review workflow.
3. **Answer stability.** Individual answers vary between runs, but the total is fairly stable. In the two 2026-12-09 runs, 386 questions were right in both (internal checker) and 50 were right in only one of them (26 and 24); the official scores were 79.00 and 78.20.

## Files

- `results/predict_mini_dev_2026_PostgreSQL.json`: run 1 predictions in BIRD format, keyed by positions 0–499 of the 2026 data file.
- `results/predict_mini_dev_2026_PostgreSQL_run2.json`: run 2 predictions, same format.
- `results/eval_ex_2026.txt`, `results/eval_ex_2026_rescore.txt`: official `evaluation_ex.py` output for run 1 (79.00 and 79.20).
- `results/eval_ex_2026_run2.txt`: official output for run 2 (78.20).
- `results/2026-12-08/`: predictions and scoring of the earlier 77.40 version.

## Reproducing the score

```bash
python3 -u evaluation_ex.py --db_root_path ./ \
  --predicted_sql_path predict_mini_dev_2026_PostgreSQL.json \
  --ground_truth_path mini_dev_postgresql_gold.sql \
  --num_cpus 8 --meta_time_out 30.0 --sql_dialect PostgreSQL \
  --diff_json_path mini_dev_postgresql.jsonl --output_log_path eval.txt
```

`mini_dev_postgresql_gold.sql` (one `SQL<TAB>db_id` per line) and the `.jsonl` file are built from `data/mini_dev_postgresql.jsonl` of the 2026 release, in file order. The database is the official PostgreSQL dump.

The platform itself is proprietary. The predictions and the scoring above can be checked independently, but the generation pipeline is not public.

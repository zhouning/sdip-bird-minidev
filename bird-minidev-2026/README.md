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
- **Execution Accuracy (EX): 77.40%**, from the official `evaluation_ex.py` (default `--meta_time_out 30.0`) against the 2026 gold set.
  - Three scoring runs of the same prediction file gave 77.60, 77.60 and 77.40: one challenging question finishes close to the 30 s timeout. We report the lower value.
  - A second, independent generation run with the identical configuration (same day) scored 77.60 with the official script. Across both generation runs and repeated scoring, EX was between 77.40 and 77.60. The submitted prediction file is the first run.
- **Oracle Knowledge:** Yes. BIRD's evidence hint is included in the input.

| Difficulty (2026 labels) | EX | Tasks |
|---|---|---|
| Simple | 75.00% | 8 |
| Moderate | 71.88% | 32 |
| Challenging | 77.83% | 460 |
| **Total** | **77.40%** | 500 |

**Where the points go.** Of the 500 questions:

- 494 have a predicted SQL. The other 6 are 5 questions where the platform declined to answer and 1 query that timed out on our side; they are scored as wrong.
- Our internal checker, which compares result sets with numbers rounded to 6 significant digits, counts 405 correct. The official script compares rows exactly, so 13 numerically correct answers are scored wrong because of `numeric` versus `float` types or the last digits of a float (for example `Decimal('0.8000000000000000')` versus `0.7999999999999972`). We did not change any prediction to match the gold types.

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
   - a post-execution check fires (once each): an aggregate over a one-to-many join counts the "one" side repeatedly (fan-out), or a grouped result has fewer groups than the grouping table has under its own conditions (groups with zero matches were dropped). These checks report facts only; the model decides from the question whether to change the query.

   There are at most 3 rounds and a 600 s budget. One candidate per question: no voting, no self-consistency, no fine-tuning, and the few-shot retriever is off.

**SQL gateway (deterministic, no LLM).** One SELECT only; tables must be concepts, columns must be bound attributes, joins between concept tables must use declared keys, functions must be on an allow-list, and identifiers that collide with SQL keywords are quoted. It checks the schema fingerprint, then runs the query read-only with a 90 s statement timeout and a 5,000-row limit (a truncated result counts as wrong).

**Submission SQL.** The platform runs on a view layer with snake_case names. Each predicted SQL was rewritten back to the official names, and every rewritten query was re-executed on the official database to confirm it returns the same rows as the original.

**Run conditions.** 2026-12-08, one pass, 6 questions in flight at once. Accuracy is unaffected by concurrency; response time was median 18.6 s, 90th percentile 33.5 s under that load.

## What we used during development (please read)

This is a **development** number, not a held-out one.

1. **We improved the platform on this same set.** Between 2026-12-05 and 2026-12-08 we ran these 500 questions (and a 265-question subset) repeatedly, analysed the misses, and added general platform capabilities: the measured data facts in step 2, identity keys, and the fan-out and dropped-group checks in step 3. We did not add per-question rules, and no prediction was edited by hand. Our own full runs with the same model went from 74.2% (2026-12-06) to 81.2% (2026-12-08) on our internal checker.
2. **The semantic layer was built from the schema and BIRD's own descriptions.** Concepts and attributes come from the database schema and the `database_description` CSVs; join cardinalities and data facts are measured from the data. Value notes were proposed from data profiling and approved in the platform's review workflow.
3. **Answer stability.** Individual answers vary between runs (on a 265-question subset, 221 questions were right in at least one of two runs against 207 in a single run), but the total was stable: two full runs of the 500 questions scored 77.40 and 77.60 on the official script.

## Files

- `results/predict_mini_dev_2026_PostgreSQL.json`: predictions in BIRD format, keyed by positions 0–499 of the 2026 data file.
- `results/eval_ex_2026.txt`: official `evaluation_ex.py` output against the 2026 gold.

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

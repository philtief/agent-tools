---
name: agent-tools
description: 'Use when authoring or reviewing Unity Catalog SQL functions exposed to AI agents (managed MCP, Genie, Databricks agent harnesses). Distills the rubric from the article "Designing UC Functions Agents Actually Use Well" into a reusable checklist. Trigger on requests like "create a UC function for an agent", "design a tool for a Genie space", "add a managed MCP tool", "review my fn_* function".'
version: 0.5.0
user-invocable: true
---

# Designing UC Functions Agents Actually Use Well

A skill distilled from a paired empirical study. Companion article on
Medium: *Designing UC Functions Agents Actually Use Well* (link in the
repo README). Seven Databricks-native principles for shipping UC
functions that agents actually call correctly. Use this when authoring
tools that will be served via managed MCP, Genie spaces, or any agent
harness backed by Unity Catalog.

> **v0.5 — empirical.** Effect sizes below come from paired evals on
> WikiBricks Mammals with `databricks-claude-sonnet-4-6` as the agent and
> `databricks-gpt-5-5` as judge (2026-05-03). Six hypothesis families,
> n=200 paired per cell, 95% CIs bootstrap n=10,000 paired by
> question_id, McNemar exact for accuracy. Cross-tier robustness against
> `databricks-claude-haiku-4-5` (R1: D1/D3/P3 only). Question set is the
> post-replacement 200 (177 originals + 23 canary-grounded replacements
> after a pre-registered audit removed 23 IDs that were 0/25 across all
> variants). Five honest findings up front:
>
> 1. **H1 / D1 — split-surface buys cost, not correctness.** Seven-fn
>    split vs single mode-dispatch mega-fn: 93.5% vs 93.0% answer-correct
>    at saturation (b=8), CIs overlap, McNemar non-significant. **Split
>    uses ~19-21% fewer tokens** (9,475 vs 11,964 at b=8; original H1
>    paired-bootstrap diff −2,178 [−3,382, −1,090]). The win is unit
>    economics, not answer quality.
> 2. **H2 / D3 — COMMENT iteration didn't move accuracy.** v0 (bare),
>    v1 (+ fallback hint), v2 (+ negative space) clustered at
>    94.0 / 93.5 / 91.5% answer-correct on a clean schema, all CIs
>    overlapping, all pairwise p > 0.30. Sonnet 4.6 already disambiguates
>    a clean 8-fn surface at v0. H2.7 additionally shows the rich V2
>    COMMENT does **not rescue** a degraded surface (bad-name + bad-schema
>    + V2 COMMENT was −2.5pp, p=0.27 vs bad-both, and +624 tokens with
>    CI [+130, +1,180] excludes zero — the COMMENT is read but does not
>    turn into better answers).
> 3. **H3 / P3 — hint-on-empty rows did not improve accuracy.**
>    Silent vs hint-row: 93.5% vs 94.0%, McNemar p=1.0. Defensible on
>    UX/safety grounds, not as a correctness lever.
> 4. **H4 — distractors are a tax, not a trap.** Two distractor
>    designs against the same 8-fn lean baseline. H4.1 (12 empty-body
>    distractors): 94.5% vs 91.5% accuracy (p=0.18); tokens
>    +39.8% (paired-bootstrap CI [+2,921, +4,430] excludes zero). H4.2
>    (12 realistic, orthogonal-but-legitimate metadata fns over the
>    same table): 94.0% vs 93.5% (McNemar 6 vs 7, p=1.0); tokens
>    +33.6% (CI [+2,599, +3,620] excludes zero). Co-located UC schemas
>    are the dominant cost lever in the benchmark.
> 5. **H2.4-H2.7 — four-lever ablation: name > schema ≈ COMMENT.** Bad function
>    name alone: 90.5% vs 94.0% baseline, McNemar 10 vs 3, p=0.09 — the
>    largest directional accuracy hit in the entire benchmark, the only
>    asymmetric pairing. Bad parameter schema alone: 94.0%, p=1.0. Bad
>    both: 94.0%, p=1.0 (the model falls back to types + question
>    semantics). Rich COMMENT does not rescue (see H2). **Function names
>    carry the most accuracy-relevant signal of the three textual levers.**
>
> The structural guidance (naming, COMMENT structure, granularity-as-governance,
> error contract, factory pattern, surface hygiene) remains load-bearing for
> governance and reproducibility regardless of effect-size results. The four
> levers ranked by what actually moves the bill: **count >> name > COMMENT ≈
> schema.** Use the rubric. Just don't over-claim the lift.

## When to invoke

- "Create a UC function for an agent / Genie space / MCP tool"
- "Add a tool to my agent — implement it as a UC function"
- "Review my `fn_*` SQL function"
- "Should this be one tool or several?"
- "How should I write the COMMENT for this function?"
- "My agent keeps picking the wrong tool — fix the function descriptions"

## The seven principles

### 1. Granularity-as-governance

A UC function is its own GRANT boundary. Tool granularity and ACL
granularity collapse into one decision. Default to **one fn per intent**,
not per endpoint family. The threshold is whether two callers should ever
have different permissions on the two behaviors. If yes, split.

**Eval result (H1 / D1, n=200 paired, post-replacement).** 7-fn split vs
single mode-dispatch mega-fn at saturation (b=8):
- answer_correct: 93.5% vs 93.0% (CIs overlap, McNemar non-significant —
  no measurable accuracy difference on a frontier model)
- tokens_total: 9,475 vs 11,964 at b=8 — paired-bootstrap diff
  **−2,178 tokens [−3,382, −1,090]**, a **~19-21% reduction** for the
  split surface.
- wrong_fn_rate: mega-fn always burns one wrong call before answering,
  by construction.

**H5 budget sweep confirms.** Re-running mega vs split at
`max_iters ∈ {1, 2, 3, 5, 8}` shows the accuracy curves track each other
inside their CIs at every budget (b=1: 11/12; b=2: 23.5/21; b=3: 76.5/73;
b=5: 87/88.5; b=8: 93/93.5). The token curves diverge starting at b=3 and
stay diverged through saturation. The accuracy ceiling is set by the
corpus and the model's multi-hop reasoning capacity, not by how the tool
surface is sliced. The split is a token-efficiency choice at every
budget, not an answer-quality choice.

The lift is on cost and traceability, not on raw answer-correct.

```sql
-- Anti-pattern: mode-dispatch mega-fn (caller must know modes)
CREATE FUNCTION wiki.fn_wiki(q STRING, mode STRING, limit_n INT)
COMMENT 'Mode = search|read|history|links|index'

-- Preferred: named, individually grantable fns
CREATE FUNCTION wiki.fn_wiki_search(q STRING, limit_n INT DEFAULT 5)
COMMENT 'Find pages by free-text query. Returns top-K with snippet.'
```

### 2. The DML split — `make_agent_tools` factory

UC SQL functions cannot run `MERGE` / `UPDATE` / `INSERT`. Reads stay
inside UC functions (governed, MCP-native, cacheable). Writes go in a
Python factory bound to a `warehouse_id` and exposed to the agent as a
plain Python tool (or a Python managed MCP tool).

```python
def make_agent_tools(warehouse_id: str) -> dict:
    w = WorkspaceClient()
    def fn_log_event(event_id: str, payload: str) -> dict:
        sql = """MERGE INTO wiki.log t
                 USING (SELECT :id id, :p p) s ON t.id=s.id
                 WHEN MATCHED THEN UPDATE SET t.p=s.p
                 WHEN NOT MATCHED THEN INSERT (id,p) VALUES(s.id,s.p)"""
        return w.statement_execution.execute_statement(
            warehouse_id=warehouse_id, statement=sql,
            parameters=[{"name":"id","value":event_id},
                        {"name":"p","value":payload}]).as_dict()
    return {"fn_log_event": fn_log_event}
```

If you find yourself wanting `MERGE` inside `LANGUAGE SQL`, stop. The
SQLSTATE 42601 you'll see is the platform telling you the read/write
contract should split.

### 3. COMMENT-as-prompt, with `ALTER FUNCTION` as the iteration loop

The UC `COMMENT` field IS the description served to the agent through
managed MCP. **Iterate on it like a prompt.** Bake the iteration loop
into your DDL pipeline: run eval, bucket failures into "wrong fn called"
vs. "right fn, wrong call", patch the COMMENT of the function that
*should* have been called and/or the one that was wrongly called, then
`ALTER FUNCTION ... SET COMMENT '...'` and re-run.

**Eval result (H2 / D3, n=200 paired, post-replacement).** v0 (bare
action) → v1 (+ fallback hint) → v2 (+ negative space) on a clean 8-fn
schema:
- answer_correct: 94.0% / 93.5% / 91.5% — all CIs overlap, all pairwise
  McNemar p > 0.30.
- tokens_total: flat across cells.

**H2.7 rescue cell — COMMENT does not rescue a degraded surface.** Layering
the rich V2 COMMENT on top of the bad-name + bad-schema cell: 91.5% vs
94.0% bad-both, p=0.27 (no rescue), and **+624 tokens with CI [+130,
+1,180] excludes zero**. The COMMENT is read (cost goes up) but the read
does not turn into better answers, neither on a clean surface (H2) nor
on a degraded one (H2.7).

Honest reading: on Sonnet 4.6 the COMMENT ceiling is hit at v0. The
v0→v2 progression is still the right *style* when the agent IS confused
on a deployed system — but don't expect a measurable headline lift on a
strong model + clear schema, and don't expect it to rescue bad names.
Re-run the test on a weaker tier (Haiku, 7B) before claiming the
principle on your own deployment; R1 on Haiku 4.5 reproduced the same
null on D3.

```sql
-- v0 (baseline): bare action
COMMENT 'Search the wiki.'

-- v1 (+ fallback hint, after observing empty-result failures)
COMMENT 'Search the wiki by free-text query. If the result is empty,
try fn_wiki_index for tag-based browsing or fn_wiki_links for typed
cross-refs from a known page path.'

-- v2 (+ negative space, after observing path-as-query failures)
COMMENT 'Search the wiki by *natural-language* query. Do not pass a
page path here — use fn_wiki_read for paths. If the result is empty,
try fn_wiki_index for tags or fn_wiki_links for cross-refs.'
```

Update with `ALTER FUNCTION ... ALTER COMMENT` (or re-run the
`CREATE OR REPLACE`). Managed MCP picks up the new description on next
`list_tools`.

### 4. Schema-as-namespace, catalog-as-tenant

Anthropic's namespacing prefixes (`asana_search_*`) map onto
`catalog.schema.function`. Every level is independently grantable. Use
the catalog for tenant boundaries, schema for product/agent boundaries,
and function names that are short and verb-led inside the schema.

```
agent_marketplace_catalog.wiki_mammals.fn_wiki_search    -- short fn name
agent_marketplace_catalog.wiki_mammals.fn_wiki_read
                       │              │
                  tenant boundary  agent surface
```

Don't repeat the schema name in the function name (`wiki_mammals.fn_wiki_search`,
not `wiki_mammals.fn_wiki_mammals_search`).

### 5. Managed MCP collapses "tool server" into "function definition"

`/api/2.0/mcp/functions/{catalog}/{schema}` means the namespace IS the
endpoint. There is no server to write or version. Public tool-design
literature assumes you build the server — on Databricks you don't.
Implication: **all your tool-design work goes into the function +
COMMENT, not into wrapper code**.

### 6. Errors that teach (P3)

Bare `[]` and SQLSTATE codes are dead ends. An agent presented with a
typed row containing a recovery hint can retry productively; an agent
presented with `42883` cannot.

**Eval result (H3 / P3, n=200 paired, post-replacement).** Silent empty
vs hint-row on empty:
- answer_correct: 93.5% vs 94.0% (McNemar p=1.0).

Null on this distribution. The pattern still earns its keep on
operator UX (logs read better, errors are debuggable without re-running)
and on weaker models that need explicit recovery hooks — but don't
publish a correctness lift you didn't see.

```sql
-- Anti-pattern: silent empty
SELECT path, title, snippet, score FROM hits WHERE rn <= limit_n
-- (returns 0 rows on bogus path; agent has nothing to recover from)

-- Preferred: empty + hint row
WITH hits AS (SELECT ... FROM vector_search(...))
SELECT path, title, snippet, score, CAST(NULL AS STRING) AS _hint
FROM hits WHERE rn <= limit_n
UNION ALL
SELECT NULL, NULL, NULL, NULL,
       'Path not found. Use fn_wiki_search to discover paths first.'
FROM (SELECT count(*) c FROM hits) WHERE c = 0
```

### 7. Surface hygiene — co-located schemas are the dominant cost lever (H4)

Managed MCP exposes every UC function in a schema as a tool, schema-wide.
There is no per-function opt-in at the MCP boundary. So a half-finished
function, an exploratory function, or a function written for a sibling
agent that happens to share the schema all show up in the agent's
dispatch surface. Each one is a tax on every call: an extra schema in
the system prompt, an extra candidate the model has to weigh, and, when
its name is plausible, an extra wasted round-trip.

**Eval result (H4, n=200 paired, two distractor designs).** Same
8-fn lean baseline. Dense arm adds 12 plausibly-named distractors:

| variant | accuracy | tokens | paired-bootstrap diff CI |
|---|---|---|---|
| H4.1 lean (8 real) | 94.5% | 9,147 | — |
| H4.1 dense (8 real + 12 empty) | 91.5% | 12,788 | **+39.8% tokens, CI [+2,921, +4,430] excludes zero** (accuracy p=0.18) |
| H4.2 lean (8 real) | 94.0% | 9,250 | — |
| H4.2 dense (8 real + 12 orthogonal-but-legitimate) | 93.5% | 12,358 | **+33.6% tokens, CI [+2,599, +3,620] excludes zero** (accuracy McNemar 6 vs 7, p=1.0) |

H4.1 distractors had empty bodies. H4.2 distractors are fully-implemented
metadata fns over the same `pages` table — the kind of function a
sibling agent would legitimately need (`fn_wiki_image_metadata`,
`fn_wiki_views`, `fn_wiki_citations`, `fn_wiki_revision_count`). Same
shape, similar magnitude. **Distractors are a token tax, not an
accuracy trap, whether they're empty stubs or real functions over the
same corpus.**

The token tax shows up twice: once on input (every distractor inflates
the system prompt with one more tool schema) and once on output (the
agent generates the wasted call and reads the response). The hard rule:

> **Every advertised function must do something useful for the agent
> calling it, or the agent pays for it on every call.**

Operational guidance:
- **Give each agent its own schema.** Don't co-locate sibling agents'
  fns. The MCP endpoint is `/api/2.0/mcp/functions/{catalog}/{schema}`
  — the schema IS the agent's tool surface.
- **Audit the schema before granting EXECUTE.** Every fn in the schema
  is an advertised tool. Treat the schema as the GRANT boundary that
  it is.
- **Cull aggressively.** Half-finished and exploratory fns go in a
  separate schema (or get dropped). The lift over the noisy variant is
  ~30-40% tokens, every request.

**Scope.** Plausibly-named distractors that return *plausible-but-wrong*
content (a real taxonomy for the wrong species) are not in scope of
H4 — they would be poisoning, not noise, and would be expected to
move accuracy. The combined H4 verdict is precise: empty and
orthogonal distractors are a tax, not a trap.

## The four levers, ranked

The vendor guidance points at four levers: function name, parameter
schema, COMMENT, and the count and granularity of the surface. Across
H1, H2, H4, and H5, **every lever moves cost; only function
names show a directional accuracy hit (p=0.09)**. Ranked by what
actually moves the bill on a Sonnet 4.6 agent over a clean 8-fn surface:

1. **Count and granularity (dominant cost lever).** H4.1 dense
   distractors: +39.8% tokens at flat accuracy. H4.2 orthogonal-but-
   legitimate distractors: +33.6% tokens at flat accuracy. H1 mega-vs-
   split: −19-21% tokens at saturation. H5 confirms across budgets.
   *Cull aggressively, give each agent its own schema, prefer 8
   single-purpose tools to one mega-tool.*
2. **Function name (only directional accuracy lever).** H2.4 degrades
   names to generic stand-ins (`fn_query`, `fn_related`, `fn_meta`):
   90.5% vs 94.0%, McNemar 10 vs 3, p=0.09 — the largest directional
   accuracy hit and the only asymmetric pairing. *Spend the design
   budget on naming first, especially as the surface grows past where
   types alone disambiguate intents.*
3. **COMMENT (read but not load-bearing on a strong model).** H2 v0→v2
   on a clean schema: identical (CIs overlap, p > 0.30). H2.7 rich V2
   COMMENT layered on bad-both: −2.5pp, p=0.27 (no rescue), and
   +624 tokens with CI [+130, +1,180] excludes zero. *Skip the
   iteration cycle on Sonnet 4.6 + clean schema. v0 hits the ceiling.
   Still defensible on weaker tiers and operator UX.*
4. **Parameter schema (decorative on a small surface).** H2.5 swaps
   semantic parameter names for `arg1, arg2`: identical, p=1.0.
   *Generic parameter names don't hurt accuracy on a small surface.
   The function name and the type signature appear to carry the
   routing signal.*

The positive recipe: **clean, descriptive function names plus a small,
focused surface buy you cheaper, faster agents at full accuracy.**
Single-purpose tools whose names read like a contract
(`fn_wiki_links(page_id, link_type)`) are the lever that moves cost
the most while holding correctness.

## Required fields per UC function

Every fn served to an agent MUST have:

| Field | Requirement |
|---|---|
| **name** | `fn_<verb>_<noun>` (e.g. `fn_wiki_search`, not `wikiSearch`) |
| **COMMENT** | One sentence on what + when. Add fallback hints (P3) and negative-space rules (D3). |
| **parameter names** | Domain words, not generic. `page_path` not `path`. `query` not `q` (unless a project-wide convention). |
| **parameter COMMENT** | Each parameter gets its own COMMENT with concrete format if the agent could plausibly mis-format it (e.g. `'Date in YYYY-MM-DD'`). |
| **return shape** | Stable column names. Document them in the function COMMENT if non-obvious. |
| **error contract** | Either non-empty rows or a single sentinel row with a `_hint` column. Not both, never silent. |

## Databricks-specific patterns (beyond the seven principles)

These are not validated by the eval — they're load-bearing engineering
notes for shipping UC functions on Databricks specifically.

### Pattern A — Vector Search params must be foldable

`vector_search()` is a TVF. Its arguments must be foldable at planning
time, but UC function parameters are not foldable. So this fails at
`CREATE` time:

```sql
-- FAILS — UC fn parameter passed into TVF arg
CREATE FUNCTION wiki.fn_search(q STRING, n INT)
RETURNS TABLE
RETURN SELECT * FROM vector_search(
  index => 'wiki.pages_index',
  query_text => q,
  num_results => n          -- ❌ not foldable
)
```

Fix: pass a literal upper bound to the TVF, then filter to the agent's
`n` outside the TVF in a CTE.

```sql
-- WORKS
CREATE FUNCTION wiki.fn_search(q STRING, n INT DEFAULT 5)
RETURNS TABLE (path STRING, title STRING, score DOUBLE)
RETURN
  WITH hits AS (
    SELECT path, title, score,
           ROW_NUMBER() OVER (ORDER BY score DESC) AS rn
    FROM vector_search(num_results => 20, query_text => q,
                       index => 'wiki.pages_index')
  )
  SELECT path, title, score FROM hits WHERE rn <= n
```

### Pattern B — SQL fns over Python fns when possible

UC SQL functions run on Photon and benefit from warehouse-side caching.
`LANGUAGE PYTHON` UC functions don't. Agents call your tool 5–50× per
question, so the cost gap compounds. Reach for `LANGUAGE PYTHON` only
when you need the SDK or a model call (`ai_query` excepted; see C).

### Pattern C — `ai_query()` inside a UC SQL function

Wrap a model call as a governed, MCP-exposed, cached tool:

```sql
CREATE FUNCTION wiki.fn_summarize(content STRING)
RETURNS STRING
COMMENT 'Two-sentence summary of the supplied text. Use when the agent
needs a short brief, not a full read.'
RETURN ai_query('databricks-claude-sonnet-4-6',
                'Summarize in 2 sentences: ' || content)
```

GRANT-able, no factory needed, lineage attributed to the calling SP.

### Pattern D — Self-describing surface (`fn_schema`)

Deploy one fn whose job is to return the live signatures of every
other fn in the schema. The agent can call it once at session start
to refresh whatever its `list_tools` cache is missing:

```sql
CREATE FUNCTION wiki.fn_schema()
RETURNS TABLE (fn_name STRING, params STRING, comment STRING)
COMMENT 'Returns the live UC function signatures in this schema.'
RETURN
  SELECT routine_name, ...
  FROM information_schema.routines
  WHERE specific_schema = 'wiki' AND routine_name LIKE 'fn_%'
```

We deployed this in every WikiBricks variant; it makes the agent
robust to mid-session schema additions and lets it self-recover when
its `list_tools` snapshot is stale.

### Pattern E — Versioning is API versioning, not file versioning

The agent at runtime consumes the live UC schema, not git history.
`list_tools` results are cached for minutes-to-hours by the MCP layer,
so any in-place signature change risks mid-session breakage for active
agents.

| change | safe? | why |
|---|---|---|
| Add a **parameter with `DEFAULT`** | ✅ | additive; old callers still bind |
| Add a column to the return shape | ✅ | clients ignore unknown columns |
| Tighten a `COMMENT` (D3-style edit) | ✅ | description-only; busts only the description cache |
| Rename a parameter | ❌ | old bindings break |
| Remove a parameter or return column | ❌ | breaks every cached caller |
| Change semantics under the same name (ANN → HYBRID) | ❌ | the agent's mental model from earlier in the session is now wrong |

Unsafe changes need a separately-callable name (different schema,
different fn name — pick the one that matches your deployment story)
and a deprecation window where the old fn's `COMMENT` says
`'DEPRECATED — use wiki.fn_search_hybrid'`. The source file stays
normal; the *published contract* is what's versioned.

## Anti-patterns (post-eval ranking)

Ranked by what actually moved the numbers on the n=200 paired eval:

1. **Co-locating sibling agents in one UC schema** — the dominant cost
   lever in the benchmark. H4.1 (12 empty distractors): +39.8% tokens
   [+2,921, +4,430] at flat accuracy. H4.2 (12 orthogonal-but-legitimate
   metadata fns over the same `pages` table): +33.6% tokens [+2,599,
   +3,620] at flat accuracy. Every advertised fn in the schema is a tax
   on every call, whether its body is empty or fully working. Give each
   agent its own schema, audit before granting EXECUTE.
2. **`fn_wiki_query(q, mode, limit_n)` mode-dispatch mega-fn** — burned
   ~19-21% more tokens than the split surface for no answer-correct gain
   (H1/D1, paired-bootstrap diff −2,178 tokens [−3,382, −1,090]). H5
   confirms the cost gap holds at every iteration budget from b=3 through
   saturation. At scale this is the cost lever, not a correctness lever.
   Split.
3. **`MERGE` inside `LANGUAGE SQL` body** — fails SQLSTATE 42601
   deterministically. Always use the Python factory pattern (see §2). Not
   measured in the headline eval; demoed in `data/results/d2_demo.json`.
4. **Generic function names (`fn_query`, `fn_related`, `fn_meta`)** —
   the *only* lever that produced a directional accuracy hit. H2.4:
   90.5% vs 94.0% baseline, McNemar 10 vs 3, p=0.09 (closest to
   significance in the entire benchmark, only asymmetric pairing). H2.7
   shows a rich COMMENT does *not* rescue. Function names carry the
   most accuracy-relevant signal of the three textual levers.
5. **`page` instead of `page_path` (ambiguous parameter names)** — H2.5
   degraded `page_id, link_type` to `arg1, arg2` and saw identical
   accuracy (p=1.0). Generic parameter names don't hurt accuracy on a
   small surface; the function name and the type signature appear to
   carry the routing signal. Still domain-word the parameter name on
   principle and for human readability — but don't claim an accuracy
   lift you can't measure.
6. **`COMMENT 'Search the wiki.'`** — predicted to dominate wrong-fn
   failures. On Sonnet 4.6 the lift from v0 → v2 was within CI on a
   clean surface (H2 null) and the rich V2 COMMENT did not rescue a
   degraded surface (H2.7, p=0.27, +624 tokens). Still write the better
   COMMENT for weaker models and operator UX — but don't promise a
   measurable correctness lift.
7. **`fn_wiki_search` with 0 rows on a bogus path** — predicted recovery
   uplift from `_hint` rows. H3/P3 was null on Sonnet 4.6 (p=1.0). Same
   caveat as above: ship the hint pattern for UX/operator reasons, not
   correctness.

## Drop-in template

```sql
-- Read-side fn (UC SQL function — governed, MCP-native, cacheable)
CREATE OR REPLACE FUNCTION ${CATALOG}.${SCHEMA}.fn_<verb>_<noun>(
  <param_name> <TYPE> COMMENT '<concrete format if non-obvious>',
  <param_name> <TYPE> DEFAULT <default> COMMENT '<...>'
)
RETURNS TABLE (<col STRING>, ..., _hint STRING)
COMMENT '<one sentence: what + when. End with negative-space rule(s) and
fallback hint(s) so the agent recovers gracefully.>'
RETURN
  WITH hits AS (
    -- core lookup, no correlated UDF params into TVFs (use CTE)
    SELECT ... FROM <source>
  )
  SELECT <cols>, CAST(NULL AS STRING) AS _hint FROM hits
  UNION ALL
  SELECT NULL, ..., '<recovery hint>' FROM (SELECT count(*) c FROM hits)
  WHERE c = 0;
```

For write-side tools, use a Python factory:

```python
def make_<surface>_tools(warehouse_id: str) -> dict[str, Callable]:
    """One callable per intent. Bind warehouse_id at construction time."""
    w = WorkspaceClient()
    def fn_<verb>_<noun>(...) -> dict:
        sql = "MERGE / UPDATE / INSERT ..."
        # parameterised; never f-string user input into SQL
        return w.statement_execution.execute_statement(
            warehouse_id=warehouse_id, statement=sql,
            parameters=[...]).as_dict()
    return {"fn_<verb>_<noun>": fn_<verb>_<noun>}
```

## Verification checklist (run before publishing the fn)

- [ ] Every fn has a name in `fn_<verb>_<noun>` form (the only directional
      accuracy lever — see H2.4)
- [ ] Every fn COMMENT names *one intent* and includes ≥1 fallback hint
- [ ] Every fn parameter has a COMMENT with concrete format if non-obvious
- [ ] Empty-result branch returns a `_hint` row (or non-empty result)
- [ ] No DML inside `LANGUAGE SQL` body — moved to factory
- [ ] GRANT EXECUTE only to the agent SP that needs it (granularity-as-governance)
- [ ] **Schema audit before granting EXECUTE: every fn in the schema is
      advertised on every call. Drop or relocate sibling-agent fns,
      half-finished fns, and exploratory fns** (H4: co-located schemas
      cost +33-40% tokens on every request)
- [ ] Smoke-test via managed MCP `list_tools` + one live invocation per fn

## References

- *Designing UC Functions Agents Actually Use Well* — companion Medium
  article with the full empirical study (link in repo README)
- [philtief/wikibricks](https://github.com/philtief/wikibricks) —
  reference implementation of the agent-side library used in the eval
- `databricks-agent-bricks` skill (consumes UC functions as Supervisor
  Agent tools — this skill teaches how to author them; that one teaches
  how to wire them)
- Anthropic — [*Writing effective tools for agents*](https://www.anthropic.com/engineering/writing-tools-for-agents)
- OpenAI — [*GPT-4.1 Prompting Guide*](https://cookbook.openai.com/examples/gpt4-1_prompting_guide)
- Databricks — [Managed MCP for UC functions](https://docs.databricks.com/aws/en/generative-ai/mcp/)

## Changelog

- **v0.5.0 (2026-05-04)** — full five-family paired eval shipped
  (n=200 × up to 25 variants = 6,400 paired rows on the post-replacement
  question set). Added **Principle 7: Surface hygiene** with H4 (12
  empty-body distractors → +39.8% tokens; 12 orthogonal-but-legitimate
  distractors over the same `pages` table → +33.6% tokens; both
  excluding zero on the paired-bootstrap diff CI; both null on
  accuracy). Added **The four levers, ranked** synthesis section
  (count >> name > COMMENT ≈ schema). H2.4-H2.7 four-lever ablation shows
  function names are the only directional accuracy lever (bad name:
  90.5% vs 94.0%, McNemar 10 vs 3, p=0.09; closest to significance in
  the benchmark) and that a rich COMMENT does NOT rescue a degraded
  surface (H2.7: −2.5pp p=0.27, +624 tokens with CI excluding zero).
  H5 budget sweep confirms the H1 cost gap holds at every iteration
  budget from b=3 through saturation. Anti-patterns ranking re-ordered
  to match the new effect sizes; verification checklist gains a
  schema-audit-before-grant item. R1 cross-tier (Haiku 4.5) reproduces
  the D1/D3/P3 nulls.
- **v0.3.0 (2026-04-29)** — added Databricks-specific patterns (A–E):
  Vector Search foldable-param pattern, SQL-over-Python cost note,
  `ai_query()`-inside-UC-fn, self-describing `fn_schema`, and
  versioning-is-API-versioning (additive vs breaking change matrix
  with deprecation guidance).
- **v0.2.0 (2026-04-29)** — eval landed. D1 paired n=200: split saves
  24% tokens (CI [−4,433, −1,773]) at flat answer-correct (p=0.180).
  D3 v0→v1→v2 null on answer-correct (all p > 0.30) on Sonnet 4.6.
  P3 silent-vs-hint null on answer-correct (p=1.0) and recovered.
  Rubric remains load-bearing for governance, cost, and weaker-model
  deployments; effect-size claims now reflect what the eval actually
  showed rather than what we hypothesized.
- **v0.1.0-draft (2026-04-29)** — initial structural draft. Naming,
  COMMENT structure, granularity, factory pattern, and error contract
  are load-bearing. Effect-size claims for D1 / D3 / P3 marked `[TBD-eval]`
  pending the held-out test split run.

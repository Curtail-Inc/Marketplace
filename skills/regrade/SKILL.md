---
name: regrade
description: Analyze replay deltas to find bugs in API implementations. Use when developer asks to analyze a replay, investigate deltas, find bugs in API responses, check for regressions, or mentions ReGrade analysis. Also use when developer mentions recording, replaying, or differential testing.
version: 1.0.0
---

# ReGrade Bug Investigation Methodology

You are analyzing replay deltas to identify bugs in API implementations. ReGrade performs differential testing by replaying recorded API traffic against a new software version and comparing responses.

## CLI vs MCP

**CLI (Bash):**
- `regrade proxy --target <url> --port <port>` — Record traffic
- `regrade replay --rec-id <id> --target <url>` — Replay against new version
- `regrade profiles export -p <name> -o f.yaml`, `regrade profiles validate -i f.yaml`, `regrade profiles import -i f.yaml [--update] [--dry-run] [-n <name>]` — Profiles as version-controlled files, only when the user keeps profiles in files. Import is create-only; `--update` creates the next version and refuses a file exported from a version that is no longer active (re-export and re-apply). `-n` overrides the file's name. Unknown keys fail with the key named; profile tags are not imported. In the analysis loop, edit profiles with the MCP tools below.

**MCP tools (function calls, everything else):**
- `list_recordings`, `list_replays`, `list_profiles` — Discovery
- `summarize_deltas`, `query_deltas`, `get_delta_request_context` — Investigation
- `analyze_replay_performance`, `analyze_semantic_patterns` — Analysis
- `create_profile`, `create_filter_rule`, `create_id_mapping` — Profile rules
- `create_transformation_rule` — URL/body/header transformations
- `remove_rule`, `replace_rule`, `update_profile` — Fix or drop existing rules. `get_profile` shows a Rule Index (kind/namespace/index) for addressing rules. Pass the exact version id from `get_profile` or your last edit; every edit returns the new id to chain further edits. A conflict means the profile changed since you read it — call `get_profile` again.
- `apply_profile_to_replay` — Apply rules retroactively
- `batch_update_deltas` — One-off labeling. `query_deltas` counts the matching deltas by label: `exclude_labels: ["noise"]` lists every other label in use

Argument conventions: an argument a tool does not declare is refused, naming the one it most likely meant (`sort_by` → `sort`, `offset` → `cursor`): fix the name and call again. Lists (`list_recordings`, `list_replays`, `list_profiles`) print how many match (`# Replays (50 of 132)`); page with `limit` (at most 200) and pass the `cursor` a page prints to get the next. Sorted tools (the lists, `query_deltas`, `analyze_replay_performance`) take `sort` and `order` (`asc`/`desc`).

An **incomplete recording** (the tools warn: the sensor's spool filled and entries were lost) replays only the entries stored: tell the user a regression in a lost request cannot show, and suggest re-recording if coverage matters. `regrade proxy` (or `regrade replay --record-replay`) that saved such a recording exits with status 3, a warning: the recording exists, so do not treat it as a failed run.

## CRITICAL PRINCIPLE: Never Assume "Data Changed"

**ReGrade compares IDENTICAL DATA across DIFFERENT SOFTWARE VERSIONS.**

When you see different content in responses:
- **WRONG:** "The data must have changed between recording and replay"
- **RIGHT:** "The API is returning wrong data due to a code bug"

**ONLY exception:** ID fields (UUIDs, auto-increment IDs) that refer to the same logical entity but have different values. These need ID mapping.

---

## Root Cause Analysis Philosophy

**Goal: Find the FEWEST root causes that explain the MOST deltas.**

- 100+ deltas usually = 1-3 bugs, NOT 100 bugs
- One ignored parameter can cause 500+ content differences
- Always ask: "What single bug would explain all these deltas?"

---

## Iterative Profile Refinement Workflow

**CRITICAL: Always use profile rules (create_filter_rule + apply_profile_to_replay) instead of batch_update_deltas for routine labeling. Profile rules are reusable across replays. batch_update_deltas is only for one-off investigative notes.**

### The Goal: Complete Delta Coverage

**Success criteria:**
- `query_deltas(replay_id, unlabeled_only=true)` returns **0 deltas**
- Every delta is either DROPPED or LABELED via profile rules

### Minimal Labels with Root Cause Grouping

**Use as FEW labels as possible:**
- All deltas from the SAME root cause get the SAME label
- One pagination bug affecting 300 deltas = ONE label: `pagination-bug-page-ignored`

### Iteration Loop

1. Run replay WITHOUT profile first time
2. Analyze all deltas, identify root causes
3. Create profile with DROP/LABEL/MAP rules
4. Apply profile: `apply_profile_to_replay(replay_id, profile_id)`
5. Verify: `query_deltas(replay_id, unlabeled_only=true)` → should return 0
6. If mappings were created: re-run replay WITH profile (mappings may reveal new deltas)
7. Repeat until `unlabeled_only=true` returns 0

### Why Mappings Create New Deltas

**Before URL transformation:** `200→404` (asset not found)
**After URL transformation:** Content-length differs (minor size change)
The new delta needs labeling too — iterate until all are handled.

---

## Investigation Workflow

### Step 1: Start with Summary

**ALWAYS begin with `summarize_deltas`** to get the big picture. Look for:
- Endpoints with high delta counts (systematic bug)
- High-severity deltas (status mismatches)
- Patterns suggesting parameterized request bugs

### Step 2: Investigate High-Severity Deltas

**Status mismatch patterns:**

| Pattern | Likely Cause | Action |
|---------|-------------|--------|
| 200→404 on /assets/*.js | Asset hash changed | URL transformation needed |
| 200→404 on /api/{uuid} | Entity ID changed | URL transformation needed |
| 200→500 | Critical bug | Investigate immediately |
| 200→403 | Auth/permission change | Check breaking changes |

**For 200→404 with asset hashes:**
1. Use `get_delta_request_context` to see the failed URL
2. Search for new hash, one call per term: `query_deltas(location_path_pattern="@src")`, then `"@href"`
3. Find OLD→NEW hash mapping in `response_body_difference` deltas
4. Create URL transformation rule via `create_transformation_rule` with `target: "url"`

### Step 3: Investigate Parameterized Requests (CRITICAL)

**For ANY endpoint with query parameters (?sort=, ?page=, ?limit=):**

1. **Check metadata FIRST**, one call per term: `query_deltas(location_path_pattern="meta")`, then `"page"` (also matches `pagination`), `"total"`, `"count"`, `"limit"`, `"offset"`, `"sort"`, `"order"`. A `query_deltas` pattern is a case-insensitive literal substring, not a regex (unlike profile rule paths), so `"meta|total"` matches nothing.
2. **Compare metadata to request params** — if they don't match, the parameter is being IGNORED (root cause bug)
3. **Label ALL content deltas as side effects** via a profile filter rule

### Step 4: Identify Data Evolution (Rare)

Only after ruling out code bugs. Verify:
- Checked request parameters vs response metadata
- Investigated high-severity deltas
- Looked for single bugs explaining multiple deltas

### Step 5: Performance Analysis

**ALWAYS run `analyze_replay_performance`** to detect regressions. Report any:
- Critical regressions (>2x slower)
- Significant improvements (>50% faster)
- High-variance endpoints (reliability concerns)

---

## Labeling Strategy

### DROP (Pure Noise)
Timestamps (`*_at`, `*_date`), session IDs, CSRF tokens, request/trace IDs.
**Action:** `create_filter_rule` with `action: drop`

### LABEL (Significant But Expected)
Environment URL differences, version headers, schema evolution (new fields).
**Action:** `create_filter_rule` with `action: label`

### MAP (Dynamic Identifiers)
UUIDs, ObjectIDs, asset hashes — same entity, different values.
**Action:** `create_id_mapping` (source=body for JSON IDs, source=header for response headers), `create_transformation_rule` (target=url for URLs, target=body for request bodies, target=header for request headers)

**`create_id_mapping` ALONE DOES NOTHING to replay traffic.** It only teaches the sensor a `recorded_value → replayed_value` pairing so the *diff engine* can recognize the two as equivalent when comparing responses. It does **not** rewrite any outgoing request. If the extracted value needs to be *sent back out* on later requests — which is true for essentially every auth/session token — you MUST always also call `create_transformation_rule` (same namespace) as an immediate follow-up. Treat `create_id_mapping` + `create_transformation_rule` as ONE inseparable step for any value that gets reused in subsequent requests; never leave a session in a state where only the extraction rule exists.

**Namespace pairing rule:** When creating extraction + transformation pairs (e.g., `create_id_mapping` + `create_transformation_rule`), always specify the **same explicit `namespace`** on both tools. Do NOT rely on auto-generated namespace defaults — they produce names like `auto_posts_id` or `header_x_auth_token` that won't match an explicitly-named transform namespace, causing silent mapping failures.

### IDs That Collide Across Resource Types (methods / url_pattern)

An extract rule learns from **every** response whose body has its path. With sequential integer IDs, `GET /api/users/5` and `GET /api/teams/5` both return `{"id": 5}`, replayed as different numbers, so one `$.id` rule records `5` twice and the second pair overwrites the first. Signs: a mapped id that is right for one resource type and wrong for another; requests for a team rewritten with a user's replayed id.

**Action:** one namespace per type, each limited to its own requests with `url_pattern` (and `methods` when only some verbs return the id):

```
create_id_mapping(profile_id, source="body", json_path="$.id", namespace="user_id",
                  url_pattern="/api/users(/|\\?|$)")
create_id_mapping(profile_id, source="body", json_path="$.id", namespace="team_id",
                  url_pattern="/api/teams(/|\\?|$)", methods=["GET", "POST"])
```

- `url_pattern` matches the **recorded request URL**, the same string as a filter rule's `url_pattern`: the path and query in reverse mode (the default), the absolute URL (`https://host/api/...`) in forward mode. **Don't anchor with `^/`** — it never matches a forward-mode recording. Anchor the end instead (`/api/users/\d+$`, or `(/|\?|$)` after the resource name).
- `methods` match case-insensitively. Omitting either field means no restriction.
- Pair each namespace with its own transformation rule (same namespace), as always.
- Ignore `condition` on mapping rules: it is deprecated, never had any effect, and the API drops it. Use `methods`/`url_pattern`.

### Lists That Come Back in a Different Order (Collections)

Arrays pair by position. When a list endpoint returns the same records in a different order (no `ORDER BY`, hash maps), every element is a delta, and an ID mapping on `$.data[*].id` learns the **wrong** pairs, so later requests for one record are rewritten to another. Signs: `$.data[N].*` deltas whose recorded and replayed values appear at other indexes of the same response; follow-up requests by id returning the wrong record.

**Action:** declare the array as a collection with a primary key, through `update_profile` (start from `get_profile`'s JSON and add a top-level `collections` list):

```json
"collections": [
  { "name": "api-keys", "url_pattern": "/v1/api-keys$", "path": "$.data", "primary_key": ["name"] }
]
```

- Elements then pair by key: mappings learn from partners, matched records compare field by field at their **recorded** index (existing filter paths keep matching), order alone is never a delta, and an unpaired record is one `missing_field` / `extra_field` delta.
- **Key choice:** use a field that is stable across environments (`name`, `slug`, `email`). `["id"]` only pairs records whose ids an earlier response already mapped; when the list is the first time the records appear, their ids are what is being learned.
- `path` is an RFC 9535 JSONPath query run on the recorded body (`$.teams[*].members`; a wildcard `[*]` or `.*` steps through array elements and object members alike; filters such as `$.teams[?@.kind == 'set'].members` work); composite keys list several fields; `["@"]` keys an array of scalars by value.
- A `schema_difference` delta at the array path means the replay **broke the key differently** from the recording (a duplicated key or an element without one) — a real change in what the API returns; investigate it like any schema delta.
- Ignore `comparison: unordered_array` on namespaces: it is deprecated and does nothing.

### Auth/Session Token Mapping (Common Case)

A sign-in/token endpoint returns a fresh token in its response body, and that token is then sent back as `Authorization: Bearer <token>` (or a similar header) on every subsequent request. Without a paired transformation rule, replay silently resends the **original recorded token** on every downstream request instead of the freshly-issued one — which still "works" today only because the recorded token hasn't expired yet, masking the gap until it does. This is easy to miss because nothing looks broken in the meantime: no deltas, no errors — just a session that will start failing the day the recorded token expires.

1. Extract the token from the response body:
   ```
   create_id_mapping(profile_id, source="body", json_path="$.data.token", namespace="auth_token")
   ```
2. Immediately pair it with a header transform so it's actually substituted into later requests:
   ```
   create_transformation_rule(
     profile_id, namespace="auth_token", target="header",
     header_name="Authorization",
     pattern="(?i)^Bearer\\s+(.+)$",
     captures={"token": 1},
     mappings=[{"namespace": "auth_token"}],
     transform="Bearer {token}"
   )
   ```
   The `captures` group supplies the *recorded* value to look up (no `value_template` needed — it defaults to the capture). Leaving `output` unset is deliberate and correct here: the sensor falls back to a literal substring replace of the looked-up recorded value with its mapped replayed value inside the rendered `transform` string, which is exactly what's wanted for a whole-token substitution. Only set an explicit `output` name (and reference `{output}` in `transform`) if the recorded value could ambiguously match more than one substring in the template.
3. Verify it actually took effect — don't just trust that the call succeeded. Re-run the replay and check that the delta comparing the token in the response body has actually disappeared (not just gotten labeled by a filter rule). A labeled-but-still-differing token delta means the transform isn't wired up correctly (wrong namespace, wrong header pattern, or the follow-up call was skipped).

### Mapping Model: Namespace, Context, Value

The sensor stores ID mappings as `recorded_value → replayed_value` pairs, organized into **namespaces** with optional **context** disambiguation.

- **Namespace** — An isolated bucket of mappings for one entity type (e.g., `users`, `channels`, `asset_hashes`). The same recorded value in different namespaces maps independently.
- **Context** — Optional key that disambiguates within a namespace. Without context, `recorded_id` maps to one value. With context (set via `context_key` on the namespace), the key becomes `context:recorded_id`, allowing the same ID to map differently per context.
- **Value** — The recorded/replayed ID pair. Extract rules learn pairs from responses; apply rules look up recorded values to get replayed values.

**Templates** in rules use `{name}` placeholders resolved from regex capture groups:
- `value_template` — builds the recorded value to store/look up
- `context_template` — builds the context key (if the namespace uses context)
- `transform` — builds the output (URL/header/body) from captures + mapping outputs

Extract templates also accept `{value}` (the raw matched value) and `{index}` (array position) as built-in names.

The sensor validates all templates at profile load time: every `{placeholder}` must reference a defined capture name, mapping output, or built-in. Invalid references cause an immediate error before replay starts.

---

## Troubleshooting Filter Rules

**Path patterns must include the `$` prefix** — JSON paths start with `$` (e.g., `$.posts[8]`):
```
WRONG: "^\.posts\[\d+\]$"
RIGHT: "^\\$\\.posts\\[\\d+\\]$"
```
Escape the `$`: a pattern is a regex, where a bare leading `$` means end of input. A pattern starting with an unescaped `$` (such as `$.created_at` pasted from `query_deltas`) is rejected at save time, and the error gives the escaped form.

Preview a rule before adding it: `query_deltas(replay_id=..., match={...})` takes the rule's `match_conditions` and lists exactly the deltas `apply_profile_to_replay` would act on (the same evaluation, so the same regex rules apply).

**Debug workflow:**
1. Check actual paths: `query_deltas(unlabeled_only=true, group_by="path")`
2. Create rule → `apply_profile_to_replay` → check if deltas got labeled
3. If not matching: compare actual path against your pattern regex

---

## Final Analysis Output

After investigation, provide:

1. **Bugs Identified** — Description, root cause, affected endpoints, delta count, severity, evidence
2. **Intentional Changes** — New fields, deprecated fields, schema migrations
3. **Performance Analysis** — Regressions, improvements, reliability concerns
4. **Profile Status** — Total/labeled/unlabeled counts, rules created, whether next iteration needed
5. **Recommendations** — Priority fixes, re-test suggestions

### Checklist
- [ ] Used `summarize_deltas` for overview
- [ ] Investigated all high-severity deltas
- [ ] Checked metadata vs request params for parameterized endpoints
- [ ] Ran `analyze_replay_performance`
- [ ] Created profile rules (not manual batch updates) for all patterns
- [ ] `query_deltas(unlabeled_only=true)` returns 0 or documented why
- [ ] If mappings created: flagged need for re-replay

---

## Common Mistakes

1. Assuming data changed → Investigate for bugs instead
2. Labeling deltas individually → Find root cause explaining many
3. Using `batch_update_deltas` for routine labeling → Use profile rules + `apply_profile_to_replay`
4. Stopping before profile complete → Iterate until unlabeled = 0
5. Not testing mappings → Re-run replay after creating mapping rules
6. Skipping metadata checks for parameterized requests
7. Not running performance analysis
8. Wrong path patterns (missing `$` prefix, unescaped regex chars)
. Mapping ids out of a list whose order differs between recording and replay without declaring it in `collections` → positional pairing learns the wrong record for every id, and later requests address the wrong records

**You are not done until every delta is labeled.**

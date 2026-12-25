# Decisions: contract between Scout and Build

Scout agent: Vellum Otter. Run finished: 2026-12-25T06:42:04Z.

## Observed
- Result table `table.torrent-list`; 75 rows on p=1 (nyaa_structure_report.md).
- Listing with an empty query: 75 rows, no info line, so no total count is available there.
- Info line on p=1: `Displaying results 1-75 out of 259 results. Please refine your search results if you can't find what you were looking for.`.
- p=2 had 75 rows, 0 shared with p=1.
- 9 page fetches at 3.0 s spacing; 0 returned 403 or 429.
- Title sample by group: explicit-jp-sub-tag 25, japanese-characters 25, other 25, source-tag 25.
- Model `gemma4:12b` (smallest installed model; none fits the GPU memory budget), digest `6114515d63c17436a7c0417d82820ac65ad643e2806c5a3c89cb62846436ed0b`.
- 24 of 24 structured-output calls were schema-valid.
- Token counts: `prompt_eval_count`, `eval_count` (first call: 199, 588).
- Model placement: 100% of the loaded model is in GPU memory (/api/ps).
- Repository: https://github.com/kaijukaijinbo/nyaa-jp-scout-logs (private), filled by the setup file on 2026-12-25T18:24:26Z.

## Differs from, or adds to, the spec
- The user types the token into the app when asked. There is no keyholder script and `token_helper_path` is not used.
- Pushing to GitHub is optional in this scout. The same files are packed into scout.zip, which Step 2 can use in place of the repository.
- The /api/chat response does NOT contain a model digest. Step 2 must read `digest` from /api/tags, matched by model name.
- Redaction by bare substring would alter ordinary text: `sk-`: 0 sample titles, 2 times in the raw pages. Step 2 should match token-shaped patterns (prefix followed by a long run of characters).

## Corrections made after the run
- The first report said the empty-query page had 0 rows. That was a scout bug: the body was gzip-compressed and was not unpacked. `nyaa_sample_latest.html` is now unpacked and has 75 rows.
- The trials ran with model thinking left ON (scout bug). `gemma4:12b` lists the `thinking` capability; the first call produced 1844 characters of thinking for 247 characters of answer, 588 output tokens. Latency and token figures in prompt_variant_trials.md and ollama_response_sample.json reflect that.
- `Number:1` and `SentenceMaker:latest` are custom models built on `gemma4:12b`. Use `gemma4:12b` itself.

## Step 2 must respect
- Unpack response bodies that start with the gzip bytes 1f 8b, whatever was requested.
- Send `"think": false` to Ollama for models that list the `thinking` capability.
- Run heuristics first: the model is far too slow to classify every row of a 259-result search with thinking on.
- Use the selectors in nyaa_structure_report.md; stop paging on an empty page, when the range end reaches the total, or when there is no next link.
- Keep at least 3 s between page fetches and honor Retry-After.
- Ask for the token when an upload is about to happen; an empty answer skips the upload. Keep it in memory only, never in a file, setting or log.
- Target Python 3.11.9 on Windows.
- The trials have no verified labels. Ship all three variants and let `eval` rank them.

## Not checked
- Rate limits at faster request spacing.
- Classifier accuracy.
- Downloading a torrent or opening a magnet link (not part of the scout).

## Measured with thinking off (added when the repository was created, 2026-12-25T18:24:20Z)
- 24 of 24 calls schema-valid. Mean 6.0 s and 58 output tokens per title, first load included.
- Thinking characters returned across all calls: 0.
- Titles answered yes, per variant: 3 of 8, 2 of 8, 2 of 8 (with thinking on: 2 of 8 for each variant).
- With thinking on, the per-variant means were 55.2, 31.3 and 25.7 s. See prompt_variant_trials_think_off.md.

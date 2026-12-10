# Validate a CSV before writing to a CRM

## Run the credential-free sample

Import the [sample starter](https://mcp.contentsweep.ai/quality/demos/crm-preflight/crm-preflight-sample.n8n.json) in n8n and select **Execute Workflow**. The two calls use bundled public fixtures and send only their case names. The blocked case identifies duplicate record 12,002. The passing case recomputes the SHA-256 of the checked CSV before putting it in the dummy destination node output. The sample uses no account or credits.

For a quick result without n8n, open the [blocked case](https://mcp.contentsweep.ai/quality/demos/crm-preflight/sample/blocked) and [clean case](https://mcp.contentsweep.ai/quality/demos/crm-preflight/sample/clean).

## Connect the worker to your CRM import

Import [the preflight sub-workflow](crm-csv-preflight-worker.n8n.json) into n8n. It calls the existing Quality Gate MCP server over Streamable HTTP and returns a decision to the parent workflow. Configure it once for all import workers in the same n8n project.

1. Configure **Operator settings** with your approved lead contract ID. Bind the same **Quality organization X-API-Key** Header Auth credential on every MCP Client node and on **Read saved quote**. Set `authorizeEvaluation` to `true` once the operator has authorized the worker to consume Quality credits for that contract. Save and publish the sub-workflow inside your n8n instance so the parent can call it.
2. Enable the Node.js `crypto` built-in in the n8n Code runner (`NODE_FUNCTION_ALLOW_BUILTIN=crypto` on self-hosted runners). Keep raw CSV out of saved execution history in the parent workflow, too.
3. In the parent, use **Execute Sub-workflow** with **Wait for Sub-Workflow Completion**. Pass one item containing `{"phase":"prepare","csv":"<original UTF-8 text>","idempotencyKey":"<stable delivery key>"}`. For a binary source, decode valid UTF-8 without modifying the bytes, including line endings or a byte-order mark. Malformed UTF-8 must stop before calling the workflow.
4. Continue to evaluation only for `status: "quoted"`. Persist `quote_id` and `idempotency_key` together with the source delivery reference in your worker's checkpoint store before evaluating. Call the same sub-workflow with `{"phase":"evaluate","csv":"<same original text>","idempotencyKey":"<saved key>","quoteId":"<saved quote ID>"}`.
5. Connect the CRM write to a strict `allow_write === true` branch. Send only `checked_csv` as UTF-8. A completed block or warning returns `findings` with rule IDs, counts and bounded record references. It also returns `allow_write: false` and omits `checked_csv`. Leave automatic writes disconnected from errors, timeouts, or missing output.

On an uncertain evaluation, call `evaluate` again with the saved quote, key and original CSV while the quote is valid. If it has expired, reconcile the existing job receipt before quoting again. Use a fresh quote and delivery key for a corrected file. Apply the delivery key to your CRM write or downstream checkpoint as well, so replaying a successful check cannot create duplicate destinations. A completed evaluation consumes one preauthorized Quality credit, including a block or warning. The workflow polls at most 25 times and leaves the parent responsible for the destination and retry policy.

This recipe accepts one flat CSV per call and uses an approved contract without a baseline. The engine accepts up to 10 MiB of original data. The MCP request envelope can reach its transport limit earlier for escape-heavy CSV. The existing HTTP import workflow remains available for binary uploads, baselines, and correction replay.

## Public release

[GitHub setup guide](https://github.com/founder-sweep/data-quality-gate-examples/tree/main/worker-preflight) · [Download the workflow JSON](https://raw.githubusercontent.com/founder-sweep/data-quality-gate-examples/main/worker-preflight/crm-csv-preflight-worker.n8n.json)

The [hosted release record](https://mcp.contentsweep.ai/quality/demos/crm-preflight/expected.json) verifies the published JSON against the hosted Quality Gate MCP. It records duplicate, warning, clean and same-job retry cases on n8n 2.42.5.

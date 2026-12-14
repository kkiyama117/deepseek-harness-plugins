# Model fallback on quota or rate limit

When a call to the configured source model fails with a configured error before any content arrives, the bundle re-issues it to each configured route in order until one answers. By default there is one route: `ollama-cloud/glm-5.3-flash` falls back to `openrouter/deepseek/deepseek-v4-flash-0731` on `QUOTA` or `RATE_LIMIT`. The user gets an answer instead of an error. Other models never fall back.

## Sub-features

- `fallback-quota` answers through the route model after a `QUOTA` failure on the source model.
- `fallback-ratelimit` does the same after `RATE_LIMIT`.
- `fallback-route-order` moves to the next route when a route also fails before content with a configured error. Any other route error reaches the user.
- `fallback-other-error` passes any other error through unchanged.
- `fallback-other-model` never sends a non-source model's call to a route.
- `fallback-after-content` does not fall back once content has streamed.

## How to get to it (user POV)

- Chat in the web UI, or run `dsh --profile headless`, with the agent model set to the source model while its provider is over quota. In the web UI the composer's `Select model` button names the selected model. It still names the source model after a route answered, so it does not show whether a fallback happened.

## Driving it with dshv

Preconditions:

- One fresh run per case: `DSHV_MOCK_SEQUENCE=<sequence> dshv up plugins/llm-fallback`, and doctor shows `include:llm-fallback` active.
- An overlay written after `up`, because the mock's port changes with every run. It points each provider at its own path prefix on the mock, so `mock.out` shows which route a request took:

```sh
BASE=$(dshv state "$RUN" mockUrl); BASE=${BASE%/v1}
OVERLAY=$(dshv state "$RUN" run)/home/fallback.yml
cat > "$OVERLAY" <<EOF
- id: llm-pi-ai
  config:
    providers:
      ollama-cloud:
        api: anthropic-messages
        baseURL: $BASE
        apiKeyEnv: DEEPSEEK_API_KEY
        models: [{ id: glm-5.3-flash }, { id: glm-5.3 }]
      openrouter:
        api: anthropic-messages
        baseURL: $BASE/openrouter
        apiKeyEnv: DEEPSEEK_API_KEY
        models: [{ id: deepseek/deepseek-v4-flash-0731 }]
      route-b:
        api: anthropic-messages
        baseURL: $BASE/route-b
        apiKeyEnv: DEEPSEEK_API_KEY
        models: [{ id: route-b-model }]
- id: agent-default-model
  config: { provider: ollama-cloud, model: glm-5.3-flash }
- id: session-title-llm
  disabled: true
EOF
```

- Cases marked `two-route chain` or `transport pair` also replace the bundle's row: append this block to the overlay. For the two-route chain, `<codes>` is `[QUOTA, RATE_LIMIT]`. For the transport pair, delete the `route-b` line and use `[TRANSPORT]`.

```yaml
- id: llm-fallback
  config:
    chains:
      ollama-cloud:
        sourceModel: glm-5.3-flash
        routes:
          - { provider: openrouter, model: deepseek/deepseek-v4-flash-0731 }
          - { provider: route-b, model: route-b-model }
    fallbackOn: <codes>
```

- **Run a case.** `dshv headless "$RUN" --patch "$OVERLAY" "Say hello"`, then `dshv logs "$RUN" mock.out`. The paths below are those of the `request` records, in order. On success `exitCode` is 0 and `text` is `mock response recovered`. On failure `exitCode` is 1, `text` is empty, and the transcript's `final` record has the error code. In the table, `default model glm-5.3` means changing `model` in the overlay's `agent-default-model` entry.

| Case | Sequence | Overlay change | Request paths | Result |
|---|---|---|---|---|
| `fallback-quota` | `quota_exceeded,success` | none | `/v1/messages`, `/openrouter/v1/messages` | success |
| `fallback-ratelimit` | `rate_limit,success` | none | `/v1/messages`, `/openrouter/v1/messages` | success |
| `fallback-route-order` | `quota_exceeded,rate_limit,success` | two-route chain | `/v1/messages`, `/openrouter/v1/messages`, `/route-b/v1/messages` | success |
| route error stops the chain | `quota_exceeded,auth_error,success` | two-route chain | `/v1/messages`, `/openrouter/v1/messages` | `AUTH` |
| `fallback-other-error` | `auth_error,success` | none | `/v1/messages` | `AUTH` |
| `fallback-other-model` | `quota_exceeded,success` | default model `glm-5.3` | `/v1/messages` | `QUOTA` |
| `fallback-other-model`, rate limit | `rate_limit,success` | default model `glm-5.3` | `/v1/messages` twice (DSH's own retry) | success |
| `fallback-after-content` | `partial_disconnect,success` | transport pair | `/v1/messages` twice (DSH's own retry) | success |
| control, before content | `connection_reset,success` | transport pair | `/v1/messages`, `/openrouter/v1/messages` | success |

- **Web UI (`fallback-quota` and its control).** Write the first overlay above to a file outside the run with the literal text `$MOCK_BASE` in place of `$BASE` (quote the heredoc delimiter, `<<'EOF'`, so the shell leaves it alone; the `route-b` provider is not needed), then run `DSHV_MOCK_SEQUENCE=quota_exceeded,success dshv up --patch <file> plugins/llm-fallback`. Add a workspace as in [workspace-attach.md](./workspace-attach.md), then `dshv web "$RUN" fill --role textbox --name "Describe what you want to build" --value "Say hello"` and `dshv web "$RUN" click --role button --name "Send message"`. `dshv web "$RUN" snapshot` shows the paragraph `mock response recovered` and the button `Select model, current glm-5.3-flash`, and `mock.out` has the request paths `/v1/messages`, `/openrouter/v1/messages`. Control: a fresh run whose overlay sets the default model to `glm-5.3`. The snapshot shows the status `Failed` with the code `QUOTA`, and `mock.out` has one request, `/v1/messages`.
- **Who answered.** Before `down`, the session log names the provider and model that answered (needs `zstdcat` on the host): `dshv exec "$RUN" -- sh -c 'zstdcat .dsh/sessions/*/<sessionId>/session.v4.jsonl.zstd' | grep -o '"replayState":{"response":{[^}]*}'`.

## Gotchas

- The session-title call uses the same model, so it falls back too and consumes entries from the mock's script. Keep `session-title-llm` disabled, or the request order is not guaranteed.
- A successful answer alone does not prove a fallback: DSH retries `RATE_LIMIT` and `TRANSPORT` on the source by itself. Check the request paths.
- `fallback-after-content` is proven only with `fallbackOn: [TRANSPORT]`. The mock cannot stream content and then fail with `QUOTA` or `RATE_LIMIT`.
- An overlay `config:` replaces the whole row config. An `llm-fallback` override without `chains` turns the plugin off (from source).
- An overlay entry with an unknown key such as `patch:` changes nothing without an error; the run then uses the default model, which also reaches the mock and succeeds (from source).
- The headless profile's `llm-pi-ai` row has no providers to copy. Every model the run selects must be listed under `models`.
- `mock.out` records the attempt, behavior, and path, never the requested model.
- In the web UI only `fallback-quota` and its control are driven. The other table rows are proven headless only.
- `dshv up --patch` gives the overlay to the web host only. A headless run in the same run needs `--patch "$(dshv state "$RUN" run)/home/up-patch-1.yml"`.
- This proves the fallback against a scripted endpoint only. It says nothing about the live OpenRouter or Ollama credentials, quotas, or model ids.
- `DSHV_MOCK_SEQUENCE` is read at `up` time. Changing the sequence needs a new run.

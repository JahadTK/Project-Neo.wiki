# API

The server speaks two APIs on one port:

- **OpenAI's** chat completions and completions at `http://127.0.0.1:8094/v1`;
- **Anthropic's** Messages API at `http://127.0.0.1:8094` (an SDK's `base_url` without `/v1`).

The model name can be anything; the API key only matters if you set one. **One request runs at a time on each card**;
others wait their turn, in the order they arrived, and a client that disconnects gives up its place, also in the queue
and during a long prompt read.

New in 0.7.0: [Anthropic's Messages API](#anthropic-api), [constrained output](#constrained-output) and strict tools,
[log-probabilities](#log-probabilities) and [`GET /metrics`](#metrics).

## Endpoints

| endpoint | |
| --- | --- |
| `POST /v1/chat/completions` | chat, streamed or not (also `/chat/completions`) |
| `POST /v1/completions` | raw prompts, control tokens included (also `/completions`) |
| `POST /completion` | llama.cpp style, with llama.cpp-style `timings` |
| `POST /v1/messages` | Anthropic's Messages API, streamed or not |
| `POST /v1/messages/count_tokens` | `{"input_tokens": n}` from Neo's own tokenizer and chat template |
| `GET /v1/models` | the model list (one entry; also `/v1/models/ID`). In Anthropic's shape when the request has an `anthropic-version` header |
| `GET /health` | whether it is loaded, how many requests run and how many wait; `503` while the model loads |
| `GET /stats` | cumulative decode steps, drafted, accepted and emitted tokens; the context size, the batch, and the free VRAM now and when the server became ready; parked and stored conversations; with several cards, one line per card with the requests it served and the conversations it took over or handed on |
| `GET /metrics` | the web page's figures in the Prometheus text format; see [Metrics](#metrics) |
| `GET /neo/stats`, `/neo/settings`, `/neo/log` | the [[Web page]]'s data |

Every path but `/health` and the web page itself needs the API key when one is set: `Authorization: Bearer KEY` or
`x-api-key: KEY`.

## A minimal request

```bash
curl -s http://127.0.0.1:8094/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages": [{"role": "user", "content": "Say hello."}], "max_tokens": 32}' \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["choices"][0]["message"]["content"])'
```

With an API key, add `-H 'Authorization: Bearer KEY'`.

## Request fields

`max_tokens` (or `max_completion_tokens`, `n_predict`), `temperature`, `top_p`, `top_k`, `min_p`, `seed`, `stop`,
`stream`, `stream_options.include_usage`, and:

- **`reasoning_effort`**: `off`, `low`, `high` or `xhigh` (also `none`, `minimal`, `medium`, `max` as aliases), or
  `chat_template_kwargs: {"enable_thinking": false}`. The server default is `xhigh` (`./neo config reasoning low`).
- **`loop_guard`**: see [[Loop guard]].
- **`return_progress: true`** with `stream`: chunks with `prompt_progress` (`total`, `cache`, `processed`, `time_ms`)
  while the prompt is read, as llama-server has them.
- **`logprobs`**, **`top_logprobs`**: see [Log-probabilities](#log-probabilities).
- **`response_format`**: see [Constrained output](#constrained-output).

Sampling defaults come from the GGUF's `general.sampling.*` keys when present (otherwise temperature 1.0, top-p 1.0, top-k
off). `usage.prompt_tokens_details.cached_tokens` says how much of the prompt did not have to be read again.

Not supported: `n` above 1.

## Tool calls

Work as with OpenAI: `tools` in, `tool_calls` out, streamed or not, several in one answer, arguments in the types the
tool's schema asks for. In a stream, each call arrives in one piece when it is complete.

- `tool_choice`: `auto`, `none`, `required` or a named function.
- `parallel_tool_calls: false` gives one call at a time.
- Text that is not a complete, well-formed call to one of your tools comes back as text.
- A tool with `"strict": true` gets arguments that follow its schema; see [Strict tools](#strict-tools).

## Reasoning

Comes back as `reasoning_content`. Clients that send it back with the history keep the model's reasoning in the
conversation, as the model expects, and later turns have less to read again.

## Images

`image_url` parts with PNG, JPEG or WebP data URLs, when image input is on. GIF, animated WebP and other formats get a
400 that names the image. See [[Images]].

## Long prompts and streaming

A stream answers at once and sends a comment line every 10 seconds while the prompt is read, so clients do not time out.
Without `stream`, set a long timeout: **60K tokens take about a minute to read.**

## Text stays text

Control tokens such as `<|im_end|>` inside a message, a file or a tool result are read as ordinary characters, so they
cannot end a message or pose as another one. Only `/v1/completions`, which takes raw prompts, still reads them as control
tokens.

## Log-probabilities

- **Chat:** `logprobs: true`, and `top_logprobs` from 0 to 20 (it needs `logprobs: true`).
- **`/v1/completions`:** `logprobs` from 0 to 20 (`true` is 0).

Both in OpenAI's formats, streamed and not. They are the model's own: the log-softmax of the logits at temperature 1,
before top-k, top-p and min-p, computed on the card from the very row that chose the token (with drafting, the verify
pass's row). In chat, `logprobs.content` covers the answer, tool calls included, and `logprobs.reasoning_content` the
reasoning.

Checked against a CPU reference in double precision from the same logits: they agree to 2.9e-6, also for drafted answers
replayed window by window (`engine/tests/test_logprobs.cu`). A request that does not ask for them runs nothing of it and
writes at the same speed; one that asks for 20 top tokens writes about 7% slower.

## Constrained output

- `response_format: {"type": "json_object"}`: the answer is one JSON object.
- `{"type": "json_schema", "json_schema": {"schema": {...}}}`: the answer is JSON that follows the schema. Supported:
  `type` (also as a list), `properties` and `required` (properties come in the schema's order; optional ones may be left
  out; others are not written), `additionalProperties` as a schema for maps, `items`, `prefixItems`, `minItems`,
  `maxItems`, `enum`, `const`, `minLength`, `maxLength`, `pattern`, `format` (`date`, `time`, `date-time`, `uuid`,
  `email`, `ipv4`; others are annotations, as in JSON Schema), `anyOf` and `oneOf` (both read as "one of these"), `allOf`
  with one schema, `nullable`, and `$ref` into `$defs` or `definitions`, recursion included.
  - Any other keyword that constrains values (`minimum`, `multipleOf`, `uniqueItems`, `not` and the like) is refused with
    a 400 that names it and where it is, so nothing the schema asks for is silently left unchecked.
  - Also refused: lengths and item counts above 10,000, `minLength` or `maxLength` together with `pattern` or `format`,
    `$ref` or `allOf` next to other keywords, and `maxItems` below the number of `prefixItems`.
- `{"type": "regex", "regex": "..."}` and `{"type": "grammar", "grammar": "..."}` (Neo's own): the whole answer matches
  a regular expression (the usual syntax without back-references, word boundaries, `\p` classes, lookarounds or named
  groups), or a grammar of rules `name ::= expression` with `"literals"`, `[classes]`, `( )`, `|`, `* + ? {m,n}`,
  starting at `root`.

### The model is shown the schema

For `json_schema` and `json_object` the server adds one line at the end of the system message (or a system message
holding only that line, if there is none), so that the model writes the right keys and values from the start and the
constraint only keeps it there:

- `json_schema`: `Answer with JSON only, following this JSON schema:` and a newline, then the schema as compact JSON;
- `json_object`: `Answer with a JSON object only.`

To leave the line out, add `"instruct": false` to `response_format`
(`{"type": "json_schema", "json_schema": {...}, "instruct": false}`). `regex`, `grammar` and strict tools add nothing (a
tool's schema is in the prompt already).

### Strict tools

A tool with `"strict": true` (OpenAI's `function.strict`, Anthropic's `strict`) gets arguments that follow its parameter
schema: the right names, the required ones, integers where it says integer, values from the enum. Its call can still be
one of several, and the answer can still be text, unless `tool_choice` asks for a call. Tools without `strict` are parsed
as always. With `response_format` as well, the answer is either the JSON or calls.

### How it behaves

- **With reasoning,** the reasoning is free and the format applies to the answer after it.
- JSON has at most 20 characters of white space between its tokens (4 before and after the value), so a model drawn to
  blank lines cannot stall on them, and strings take whole UTF-8 characters only.
- **When `max_tokens` runs out** in the middle, the answer stops there, partial, with finish reason `length` (stop reason
  `max_tokens` on the Anthropic endpoint). Nothing closes the JSON for you.
- **How it samples:** top-k, top-p and min-p cut the model's own full distribution first, then the format applies to what
  is left; if nothing the format allows survives the cuts, they are made again over the allowed tokens alone. Engines that
  apply the format first and cut after can draw differently; greedy answers are the same either way. Each step samples as
  always, then checks the token; only a token the format refuses is drawn again, on the card, from the same random numbers
  over the allowed tokens, which is the exact sample of the constrained distribution. Drafts are cut at the first token
  the format refuses.
- **What it costs:** a constrained answer writes at the same speed as any other. The check costs microseconds a token
  (about 2 to 9 us); a draw again is needed about once an answer and takes under a millisecond. Requests without a format
  run nothing of it.
- `timings.constraint` in the response: the rows drawn again, the drafts cut, and the time spent in the constraint.
- The engine follows the answer through a byte-level pushdown automaton compiled from the grammar
  (`engine/src/constrain.cpp`). Checked with 68 offline tests against the real tokenizer
  (`server/tests/test_constrain.py`) and 25 live ones (`server/tests/test_constrain_live.py`).

## Anthropic API

The Anthropic SDKs and the tools built on them work with `base_url` pointed at the server (`http://127.0.0.1:8094`,
without `/v1`) and the API key as `x-api-key` (or `Authorization: Bearer`). Any `anthropic-version` and `anthropic-beta`
headers are accepted. Tested with Anthropic's own Python SDK (`server/tests/anthropic_live.py`).

- **`POST /v1/messages`**, streamed and not, with the documented events: `message_start`, then each block's
  `content_block_start`, deltas and `content_block_stop`, then `message_delta` (stop reason and usage) and
  `message_stop`. `ping` events keep a stream alive while a long prompt is read, and an error after the stream has begun
  comes as an `error` event. A tool call's input arrives whole, in one `input_json_delta`.
- **`POST /v1/messages/count_tokens`**: `{"input_tokens": n}`.
- **`GET /v1/models`** (and `/v1/models/ID`) in Anthropic's shape when the request has an `anthropic-version` header.
- **Requests:** `system` (a string or text blocks); `user` and `assistant` messages with `text`, `image` (base64 PNG,
  JPEG or WebP; a `url` source only with `image_fetch` on), `tool_use`, `tool_result` (a string or blocks, `is_error`)
  and `thinking` blocks; `max_tokens` (required), `stop_sequences`, `temperature`, `top_p`, `top_k`; `tools` with
  `name`, `description`, `input_schema` and `strict`; `tool_choice` `auto`, `any`, `tool` and `none`, and
  `disable_parallel_tool_use`. An image inside a tool result follows the result in the prompt, since the model reads
  images in user turns.
- **Reasoning:**
  - `thinking: {"type": "disabled"}` is effort `off`;
  - `adaptive` takes the server's effort, or `output_config.effort` (`low` is `low`, `medium` and `high` are `high`,
    `xhigh` and `max` are `xhigh`);
  - `enabled` maps `budget_tokens` to the nearest effort (up to 4,096 `low`, up to 16,384 `high`, more `xhigh`), or
    takes `output_config.effort`; without either it is `high`;
  - with thinking on, the answer starts with a `thinking` block holding the model's reasoning, unless `display` is
    `omitted`. Its `signature` is made by Neo from the text and never checked, since there is nothing to verify locally.
    Sent back in the history, the block is the model's reasoning again;
  - without a `thinking` field the model reasons at the server's effort (or `output_config.effort`) and the answer shows
    no thinking block.
- **Constrained output:** `output_config.format` (`{"type": "json_schema", "schema": {...}}`) is the same as
  `response_format` with `json_schema`, and adds the same line to the system prompt (there is no `instruct` switch here);
  strict tools work as above.
- **Answers:** `msg_` ids, `text`, `thinking` and `tool_use` blocks (`toolu_` ids, `input` as an object);
  `stop_reason` `end_turn`, `max_tokens`, `stop_sequence` (with `stop_sequence`) or `tool_use`. In `usage`,
  `input_tokens` counts the prompt tokens actually read and `cache_read_input_tokens` those reused from the conversation
  Neo still held (running, parked or stored); `cache_creation_input_tokens` is always 0.
- **Errors** in Anthropic's shape: `invalid_request_error` (400), `authentication_error` (401), `not_found_error`
  (404), `request_too_large` (413), `api_error` (500), and `overloaded_error` (529) while the model loads or the server
  stops.
- **Accepted and ignored:** `cache_control` on any block (Neo's prefix reuse is automatic), `metadata`,
  `service_tier`, `redacted_thinking` blocks (there is nothing Neo can read in them), and the other fields Neo has no use
  for.
- **Refused** with a clear 400: `document` blocks (PDF and text documents), server tools such as web search and their
  blocks, GIF images.

## Metrics

`GET /metrics` gives the figures of the web page in the Prometheus text format (version 0.0.4), for a Prometheus or
Grafana of your own. Nothing is measured twice and nothing touches an answer. Counters run from the server's start. Like
every path but `/health` and the page itself, it needs the API key when one is set.

| metric | |
| --- | --- |
| `neo_info` | version, model and variant as labels (always 1) |
| `neo_up_seconds`, `neo_ready` | time since start; 1 when every card has its model loaded |
| `neo_requests_total{finish=...}` | requests by how they ended (`stop`, `length`, `tool_calls` and the like; `error`; `cancelled`: the client left) |
| `neo_requests_running`, `neo_requests_waiting` | requests reading or writing, and those waiting for a card |
| `neo_prompt_tokens_total`, `neo_prompt_tokens_read_total` | prompt tokens sent, and those actually read (the rest was reused) |
| `neo_generated_tokens_total` | tokens written |
| `neo_prompt_seconds_total`, `neo_generation_seconds_total` | time spent reading prompts (image encoding left out) and writing |
| `neo_draft_tokens_total`, `neo_draft_accepted_tokens_total` | tokens drafted (MTP and n-gram lookup), and those accepted |
| `neo_images_total`, `neo_images_encoded_total` | images in the prompts, and those encoded (the others were reused) |
| `neo_decode_tokens_per_second`, `neo_prompt_tokens_per_second` | writing speed now, all cards together; prompt reading over the last minute |
| `neo_conversations_parked`, `_parked_bytes`, `_parked_budget_bytes` | conversations parked in memory, the memory they use, and the budget |
| `neo_conversations_stored`, `_stored_bytes`, `_stored_limit_bytes` | conversations stored on the drive, their size and the limit |
| `neo_card_busy`, `neo_card_requests_total`, `neo_card_decode_tokens_per_second`, `neo_card_conversations_parked` | per card (`gpu` label) |
| `neo_gpu_memory_used_bytes`, `_memory_total_bytes`, `_temperature_celsius`, `_power_watts`, `_power_limit_watts`, `_utilization_percent`, `_sm_clock_mhz` | every card in the computer; `neo="1"` on Neo's own cards |
| `neo_cpu_utilization_percent`, `neo_cpu_temperature_celsius`, `neo_cpu_power_watts`, `neo_memory_used_bytes`, `neo_memory_total_bytes` | the processor and system memory |

## Errors

OpenAI-style requests get errors in the OpenAI format, with a `code` where it helps: `invalid_request`, `invalid_json`,
`invalid_api_key`, `invalid_image`, `invalid_response_format`, `context_length_exceeded`, `too_large` (a request over
256 MB, HTTP 413), `model_loading`, `stopping`, `not_found`. The Anthropic endpoint answers in
Anthropic's shape (above).

A prompt that is too long gets HTTP 400 (`context_length_exceeded`), also for streamed requests. An answer that reaches the
end of the context stops with `finish_reason: "length"`.

## Network access

The server listens on this computer only, unless you choose otherwise in setup or on the web page. An API key is advised
then; without one, anyone on the network can use the server. The connection is not encrypted; use it in networks you
trust, or behind a proxy with TLS. See [[Installation]].

## Several cards

One port serves every card. A conversation goes back to the card that last served it; if that card is busy, the
conversation is handed to a free card and continues there. The answer is the same either way. A client can send an
`X-Conversation-Id` header as a routing hint. See [[Several cards]].

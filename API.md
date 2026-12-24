# API

The server speaks three APIs on one port:

- **OpenAI's** chat completions and completions, and its newer **Responses API**, at `http://127.0.0.1:8094/v1`;
- **Anthropic's** Messages API at `http://127.0.0.1:8094` (an SDK's `base_url` without `/v1`).

How to point Claude Code, Codex CLI and the SDKs at it: [[Setting up tools]].

**The model's name chooses the model** (since 1.0.0): one of those that `GET /v1/models` lists. A name Neo does not know goes to the model that was loaded first, so with one model
loaded any name will do; the name of a model that is here but not loaded gets an error, or loads it ([[Models]]). The API key only matters if you set one. **One request runs at a time on each card**,
unless you let a card serve [[Several conversations]]. The others wait their turn, in the order they arrived, and a client that
disconnects gives up its place, also in the queue and during a long prompt read.

**New in 0.10.0:** the [Responses API](#responses-api); the Messages API works with Claude Code and the current SDKs, and
[**reasons only when the request has a `thinking` field**](#reasoning-in-the-messages-api); limits on whole numbers in
[schemas](#constrained-output); `max_tokens: 0` is refused in the OpenAI APIs (it used to mean no limit).

## Endpoints

| endpoint | |
| --- | --- |
| `POST /v1/chat/completions` | chat, streamed or not (also `/chat/completions`) |
| `POST /v1/completions` | raw prompts, control tokens included (also `/completions`) |
| `POST /completion` | llama.cpp style, with llama.cpp-style `timings` |
| `POST /v1/responses` | OpenAI's Responses API, streamed or not (also `/responses`); see [Responses API](#responses-api) |
| `POST /v1/responses/input_tokens` | `{"object": "response.input_tokens", "input_tokens": n}` |
| `GET`, `DELETE /v1/responses/ID`, `GET /v1/responses/ID/input_items` | a response kept in memory |
| `POST /v1/messages` | Anthropic's Messages API, streamed or not |
| `POST /v1/messages/count_tokens` | `{"input_tokens": n}` from Neo's own tokenizer and chat template |
| `GET /v1/models` | the model list (also `/v1/models/ID`): every model on this computer, the loaded ones first ([[Models]]), with the context's length (`context_length`, `max_model_len`), what the model can do, and whether it is loaded (`status`); see [The model list](#the-model-list). In Anthropic's shape (`max_input_tokens`, `capabilities`) when the request has an `anthropic-version` header |
| `GET /health` | whether a model is loaded, how many requests run and how many wait, `models` (each loaded one and its state) and `failed` (with the reason); `503` while the only model loads, and with `"status": "empty"` while none is loaded |
| `GET /stats` | cumulative decode steps, drafted, accepted and emitted tokens; the context size, the batch, and the free VRAM now and when the server became ready; parked and stored conversations; one entry per card with the requests it served and the conversations it took over or handed on, and the number of slots |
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
`stream`, `stream_options.include_usage`, and the ones below. `max_tokens` is 1 or more; `-1`, or leaving it out, means no limit
but the context.


- **`reasoning_effort`**: `off`, `low`, `high` or `xhigh` (also `none`, `minimal`, `medium`, `max` as aliases), or
  `chat_template_kwargs: {"enable_thinking": false}`. The server default is `xhigh` (`./neo config reasoning low`).
- **`reasoning`** (since 0.11.0), as with OpenRouter: `{"effort": "low"}`, `{"enabled": false}`, or `{"exclude": true}`, which leaves the
  reasoning out of the answer although the model still reasons; `include_reasoning: false` does the same. `reasoning_effort` goes first.
- **`presence_penalty`, `frequency_penalty`** (since 1.0.0, -2 to 2): each token already in the answer loses `presence_penalty` once and
  `frequency_penalty` for every time it is there. **`repetition_penalty`** (0.01 to 10, 1 is off; also `repeat_penalty`) divides the score of
  every token of the prompt or the answer. The reasoning counts as part of the answer. Control tokens, such as the end of the reasoning or of a
  tool call, get no penalty. A request without them runs exactly as without the feature; with them drafts are accepted less often.
- **`logit_bias`** (since 1.0.0): `{"token id": -100 to 100}`, at most 1,024 of them, added to the tokens' scores: -100 keeps a token out, 100
  makes it the only one. The ids are this model's own, not OpenAI's.
- **`loop_guard`**: see [[Loop guard]].
- **`return_progress: true`** with `stream`: chunks with `prompt_progress` (`total`, `cache`, `processed`, `time_ms`)
  while the prompt is read, as llama-server has them.
- **`logprobs`**, **`top_logprobs`**: see [Log-probabilities](#log-probabilities).
- **`response_format`**: see [Constrained output](#constrained-output).

Sampling defaults come from the GGUF's `general.sampling.*` keys when present (otherwise temperature 1.0, top-p 1.0, top-k
off). `usage.prompt_tokens_details.cached_tokens` says how much of the prompt did not have to be read again.

A stop string is never part of the answer, also not its beginning (before 0.10.0 the first part of one that is longer than a
token could be).

**Not supported, and refused** with the field's name (HTTP 400, `unsupported_parameter`) unless it has its neutral value: `n` above 1, `best_of`,
`echo`, `suffix`, `min_tokens`, `stop_token_ids`, `typical_p`, `tfs_z`, `top_a`, `mirostat`, `xtc_probability`, `dry_multiplier`,
`repeat_last_n` with a repetition penalty (it counts the whole conversation), `functions` and `function_call` (use `tools` and `tool_choice`),
`guided_json` and its relatives (use `response_format`), `audio`, `web_search_options`. **Accepted and ignored,** since they do not change the answer:
`user`, `metadata`, `store`, `service_tier`, `prediction`, `verbosity`, cache fields, and any field Neo does not know. Until 0.11.0 all of
them were ignored.

## The model list

Since 0.11.0 the entry of `GET /v1/models` has the fields of OpenRouter's model list, which many programs read to set themselves up:

| field | |
| --- | --- |
| `context_length`, `max_model_len`, `top_provider` | the context, in tokens |
| `architecture.input_modalities` | `text`, and `image` when image input is on |
| `supported_parameters` | the request fields the server honours |
| `reasoning` | the levels (`none`, `low`, `high`, `xhigh`), the server's default, and that it can be turned off |
| `capabilities` | `vision`, `tool_calling`, `reasoning` and `structured_outputs`, each true or false |
| `status`, `quantization` | (1.0.0) `loaded`, `loading` or `unloaded`, and the file's quant. Every model on the computer is listed, the loaded ones first |

`medium` and `minimal` are accepted in requests but not listed: they are taken as `high` and `low`. In Anthropic's shape the model has
`capabilities` as in Anthropic's own list.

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

A client that reads its stream slowly, or stops reading, holds up only itself: since 0.10.0 the answer is written at its own
speed and what the client has not taken yet waits in memory.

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
  - **Limits on whole numbers** (since 0.10.0): `minimum`, `maximum`, `exclusiveMinimum` and `exclusiveMaximum` with
    `type: "integer"` (also `["integer", "null"]`). The model cannot write a number outside them. That covers what zod 4 writes for
    `z.int()`.
  - **The same limits are refused** with `type: "number"`, without a `type`, and next to `enum` or `const`.
  - Any other keyword that constrains values is refused with a 400 that names it and where it is, so that it is not silently left
    unchecked: `multipleOf`, `uniqueItems`, `not`, `contains`, `patternProperties`, `propertyNames`, `minProperties`, `maxProperties`,
    `if`, `dependentRequired` and the like.
  - Also refused: limits that no whole number fits, lengths and item counts above 10,000, `minLength` or `maxLength` together
    with `pattern` or `format`, `$ref`, `allOf`, `anyOf` or `oneOf` next to other keywords, `allOf` with more than one schema, and
    `maxItems` below the number of `prefixItems`.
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

A parameter that is itself text is written as it is, not as JSON. It is held to its `enum`, `pattern` or `format`, and since
0.10.0 to its `minLength` and `maxLength`, up to 1,000 characters. Anything else (a longer limit, or a length next to a `pattern` or
`format`) is not checked; the server's log names it once, and you have to check it yourself.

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
  (`engine/src/constrain.cpp`). Checked offline against the real tokenizer
  (`server/tests/test_constrain.py`) and against a running server (`server/tests/test_constrain_live.py`).

## Responses API

Newer tools, Codex CLI among them, use `POST /v1/responses` instead of chat completions. OpenAI's Python and Node SDKs work
with it as they are (`responses.create`, `.stream`, `.parse`), and so do OpenAI's Agents SDK and the Vercel AI SDK. Examples, and
Codex's settings: [[Setting up tools]].

### What is supported

| field | |
| --- | --- |
| `input` | text or items: messages (`user`, `assistant`, `system`, `developer`) with text and images, `reasoning`, `function_call`, `custom_tool_call` and their outputs (text and images), `item_reference` |
| `instructions` | the first system message |
| `tools` | `function`, `custom` (free text, or a `lark` or `regex` grammar), `namespace`, and a `tool_search` that the client runs |
| `tool_choice` | `auto`, `none`, `required`, a named function or custom tool, `allowed_tools` |
| `parallel_tool_calls`, `max_output_tokens`, `temperature`, `top_p`, `metadata` | as documented by OpenAI |
| `reasoning.effort` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, as in chat completions |
| `text.format` | `text`, `json_object`, `json_schema`; always enforced, see [Constrained output](#constrained-output) |
| `include` | `reasoning.encrypted_content`, `message.output_text.logprobs` (with `top_logprobs`) |
| `truncation` | `disabled` (the default): a prompt that does not fit is refused with `context_length_exceeded`. `auto`: the oldest turns are left out |
| `store`, `previous_response_id` | see [Stored responses](#stored-responses) |
| `top_k`, `min_p`, `seed`, `stop`, `loop_guard`, `presence_penalty`, `frequency_penalty`, `repetition_penalty`, `logit_bias` | Neo's own, as in chat completions (`extra_body` in the Python SDK) |

**Read and ignored,** since they change nothing here: `user`, `safety_identifier`, `prompt_cache_key` and the other cache fields (reuse
is automatic), `service_tier` (the response says `default`), `max_tool_calls`, `text.verbosity`, `stream_options`,
`reasoning.summary`, an image's `detail`.

**Refused,** with an error that names the field: `background`, `conversation`, `prompt`, `moderation`, `context_management`, files and
audio, `/compact`, `/cancel`, the WebSocket transport (426, which makes clients use HTTP), and the tools that OpenAI runs or defines
(`file_search`, `code_interpreter`, `mcp`, `computer`, `shell`, `apply_patch` and the like).

**Web search, image generation and OpenAI's own `tool_search`** are left out when the request also has tools that the client runs, because
some clients always offer them. The model is not told of them, the response's `tools` does not list them, and the log has a line. A
request that has only such tools is refused.

### Custom tools

A `custom` tool takes text instead of JSON. With a `format` of type `grammar`, the text is held to a Lark grammar or a regular
expression while it is written, and the grammar is shown to the model in the tool's description. Of Lark: rules and terminals, `|`,
groups, `?`, `*`, `+`, `~n..m`, `"text"i`, ranges, `/regex/` with the flags `i` and `s`, aliases, `%import common.NAME`, `%ignore`, and
left recursion. Templates, other imports, `%declare`, lookarounds and back-references are refused with the line they are in.

### Reasoning items

The model's reasoning is in the `reasoning` item's `content`, as `reasoning_text` (streamed as `response.reasoning_text.delta`).
`summary` is always empty: Neo makes no summaries.

Send the item back with the rest of the output, and the next prompt begins with the tokens the card already has. With
`include: ["reasoning.encrypted_content"]` the item carries the same text a second time, for clients that return only that field.
**Despite the field's name it is not encrypted,** only encoded: it is `neo1:` and the reasoning in base64, and anyone can read it.
Another server's `encrypted_content` cannot be read and is passed over.

### Stored responses

As OpenAI documents it, a response is kept unless the request says `store: false`. Neo keeps them **in memory only**: 64 MB in all
(`./neo config responses_mb 256`; `0` keeps none), the oldest given up first, none over a restart, never on the drive. An unknown
`previous_response_id` gets a 400 with the code `previous_response_not_found`; send the whole conversation then.

With `store: false` nothing of the request is kept for this. Two things work as in the other APIs: the text of recent tool calls stays
in memory, so that they go back into the prompt exactly as the model wrote them, and the conversation itself stays on the card or
is set aside, also on the drive if you turned `conversations_disk` on ([[Long conversations]]).

### Events and errors

- Events come in the documented order with `sequence_number`, ending in `response.completed`, `response.incomplete`
  (`max_output_tokens`, also when the context is full, or `loop` when the [[Loop guard]] stopped the answer) or `response.failed`.
- A tool call comes as one delta when it is complete. One that `max_output_tokens` cut off is left out.
- While a request waits or a long prompt is read, `response.in_progress` is repeated every 10 seconds, so that clients do not give up.
- Errors have OpenAI's shape, with `param` and `code`.

## Anthropic API

The Anthropic SDKs and the tools built on them work with `base_url` pointed at the server (`http://127.0.0.1:8094`,
without `/v1`) and the API key as `x-api-key` (or `Authorization: Bearer`). Any `anthropic-version` and `anthropic-beta`
headers are accepted. Tested with Anthropic's Python and Node SDKs and with Claude Code ([[Setting up tools]]).

- **`POST /v1/messages`**, streamed and not, with the documented events: `message_start`, then each block's
  `content_block_start`, deltas and `content_block_stop`, then `message_delta` (stop reason and usage) and
  `message_stop`. `ping` events keep a stream alive while a long prompt is read, and an error after the stream has begun
  comes as an `error` event. A tool call's input arrives whole, in one `input_json_delta`.
- **`POST /v1/messages/count_tokens`**: `{"input_tokens": n}`.
- **`GET /v1/models`** (and `/v1/models/ID`) in Anthropic's shape when the request has an `anthropic-version` header.
- **Messages:** `system` (a string or text blocks); `user` and `assistant` messages with `text`, `image` (base64 PNG,
  JPEG or WebP; a `url` source only with `image_fetch` on), `tool_use`, `tool_result` (a string or blocks, `is_error`)
  and `thinking` blocks; `document` blocks of plain text and `search_result` blocks (0.10.0). An image inside a tool
  result follows the result in the prompt, since the model reads images in user turns.
- **System messages between the others** (0.10.0; Claude Code sends its environment in one) stay in their place. `clear_at` and an
  `output_config.effort` in one are followed.
- **Other fields:** `max_tokens` (required), `stop_sequences`, `temperature`, `top_p`, `top_k`. `max_tokens: 0`, without `stream`, only
  reads the prompt, for a later request that begins alike (0.10.0).
- **Tools:** `name`, `description`, `input_schema` and `strict`; `tool_choice` `auto`, `any`, `tool` and `none`, and
  `disable_parallel_tool_use`. Tools with `defer_loading` that a tool search brings in (`tool_reference`), and `tool_addition` and
  `tool_removal`, are shown to the model where they come in, so the prompt before them is not read again (0.10.0).
- **Constrained output:** `output_config.format` (`{"type": "json_schema", "schema": {...}}`) is the same as
  `response_format` with `json_schema`, and adds the same line to the system prompt (there is no `instruct` switch here);
  strict tools work as above.
- **Answers:** `msg_` ids, `text`, `thinking` and `tool_use` blocks (`toolu_` ids, `input` as an object);
  `stop_reason` `end_turn`, `max_tokens`, `stop_sequence` (with `stop_sequence`), `tool_use`, or `model_context_window_exceeded` when the
  answer filled the context. A tool call that `max_tokens` cut off is left out. In `usage`,
  `input_tokens` counts the prompt tokens actually read and `cache_read_input_tokens` those reused from the conversation
  Neo still held (running, parked or stored); `cache_creation_input_tokens` is always 0.
- **Errors** in Anthropic's shape: `invalid_request_error` (400), `authentication_error` (401), `not_found_error`
  (404), `request_too_large` (413), `api_error` (500), and `overloaded_error` (529) while the model loads or the server
  stops. A prompt that does not fit gets a 400 with "prompt is too long: N tokens > M maximum", the words at which Claude Code and
  others summarize the conversation and go on.
- **Accepted and ignored:** `cache_control` on any block (Neo's prefix reuse is automatic), `metadata`,
  `service_tier`, `redacted_thinking` blocks (there is nothing Neo can read in them), and the other fields Neo has no use
  for.
- **Refused** with a clear 400: PDF documents and files given by an id; Anthropic's own tools, such as web search, and their blocks;
  `mcp_servers`; `thread` (with the code at which the SDKs' tool runners send the whole conversation instead); skills; a last message
  of the assistant's (prefill); GIF images.

### Reasoning in the Messages API

**Changed in 0.10.0: without a `thinking` field the model does not reason.** Before, it reasoned at the server's default effort, and
the answer did not show it. `output_config.effort` alone does not turn reasoning on. The OpenAI APIs are as before:
without an effort in the request the server's default applies.

To have it, send one of these:

| `thinking` | |
| --- | --- |
| `{"type": "adaptive"}` | the server's default effort, or `output_config.effort`: `low` is `low`, `medium` and `high` are `high`, `xhigh` and `max` are `xhigh` |
| `{"type": "enabled", "budget_tokens": N}` | the effort nearest to the budget: up to 4,096 `low`, up to 16,384 `high`, more `xhigh`; `output_config.effort` goes first. The budget is not a limit |
| `{"type": "disabled"}`, or no field | no reasoning |

```json
{"model": "neo", "max_tokens": 4000, "thinking": {"type": "adaptive"},
 "messages": [{"role": "user", "content": "How many primes are there below 100?"}]}
```

- The answer then starts with a `thinking` block that holds the model's reasoning. Sent back in the history, the block is the model's
  reasoning again.
- With `display: "omitted"` the block is empty and its `signature` carries the text, so the model still has it in the next turn.
- The `signature` is made by Neo and never checked; it is not encrypted.
- Reasoning counts against `max_tokens`.

## Metrics

`GET /metrics` gives the figures of the web page in the Prometheus text format (version 0.0.4), for a Prometheus or
Grafana of your own. Nothing is measured twice and nothing touches an answer. Counters run from the server's start. Like
every path but `/health` and the page itself, it needs the API key when one is set.

| metric | |
| --- | --- |
| `neo_info` | the version as a label (always 1) |
| `neo_model_ready` | per model (`model` and `variant` labels): 1 when it is loaded (1.0.0) |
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
| `neo_card_slots`, `neo_card_conversations_running` | per card: the conversations it can serve at once, and those it serves now (0.10.0) |
| `neo_card_steps_total`, `neo_card_shared_steps_total` | cards with several slots: steps of all conversations, and steps that several shared (0.10.0) |
| `neo_gpu_memory_used_bytes`, `_memory_total_bytes`, `_temperature_celsius`, `_power_watts`, `_power_limit_watts`, `_utilization_percent`, `_sm_clock_mhz` | every card in the computer; `neo="1"` on Neo's own cards |
| `neo_cpu_utilization_percent`, `neo_cpu_temperature_celsius`, `neo_cpu_power_watts`, `neo_memory_used_bytes`, `neo_memory_total_bytes` | the processor and system memory |

## Errors

OpenAI-style requests get errors in the OpenAI format, with a `code` where it helps: `invalid_request`, `invalid_json`,
`invalid_api_key`, `invalid_image`, `invalid_response_format`, `context_length_exceeded`, `too_large` (a request over
256 MB, HTTP 413), `model_loading`, `model_not_loaded` (HTTP 503: no card has the model; see [[Everyday use]]), `stopping`, `not_found`; `unsupported_parameter`; the Responses API has more, such as
`unsupported_tool` and `previous_response_not_found`. The Anthropic endpoint answers in Anthropic's shape (above). A field of the wrong type is a 400
that names it.

A prompt that is too long gets HTTP 400 (`context_length_exceeded`), also for streamed requests. An answer that reaches the
end of the context stops with `finish_reason: "length"`.

An answer that is cut off because the server stops ends with an error that says so (`stopping`): in the stream, or as HTTP 503.

## Network access

The server listens on this computer only, unless you choose otherwise in setup or on the web page. An API key is advised
then; without one, anyone on the network can use the server. The connection is not encrypted; use it in networks you
trust, or behind a proxy with TLS. See [[Installation]].

## Several cards

One port serves every card. A conversation goes back to the card that has it; if that card is busy, the
conversation is handed to a free card and continues there. The answer is the same either way. The server finds a conversation by
its tokens, so clients need not send anything for it. See [[Several cards]].

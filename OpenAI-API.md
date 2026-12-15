# OpenAI API

The server speaks the OpenAI chat completions API at `http://127.0.0.1:8094/v1`. The model name can be anything; the API
key only matters if you set one. **One request runs at a time on each card**; others wait their turn, and a client that
disconnects gives up its place.

## Endpoints

| endpoint | |
| --- | --- |
| `POST /v1/chat/completions` | chat, streamed or not |
| `POST /v1/completions` | raw prompts, control tokens included |
| `POST /completion` | llama.cpp style, with llama.cpp-style `timings` |
| `GET /v1/models` | the model list (one entry) |
| `GET /health` | whether it is loaded, how many requests run and wait |
| `GET /stats` | decode steps, drafted, accepted and emitted tokens; context, batch, free VRAM; with several cards, one line per card |

## Request fields

`max_tokens` (or `max_completion_tokens`, `n_predict`), `temperature`, `top_p`, `top_k`, `min_p`, `seed`, `stop`,
`stream`, `stream_options.include_usage`, and:

- **`reasoning_effort`**: `off`, `low`, `high` or `xhigh` (also `none`, `minimal`, `medium`, `max` as aliases), or
  `chat_template_kwargs: {"enable_thinking": false}`. The server default is `xhigh` (`./neo config reasoning low`).
- **`loop_guard`**: see [[Loop guard]].
- **`return_progress: true`** with `stream`: chunks with `prompt_progress` (`total`, `cache`, `processed`, `time_ms`)
  while the prompt is read, as llama-server has them.

Sampling defaults come from the GGUF's `general.sampling.*` keys when present (otherwise temperature 1.0, top-p 1.0, top-k
off). `usage.prompt_tokens_details.cached_tokens` says how much of the prompt did not have to be read again.

## Images

`image_url` parts with PNG, JPEG or WebP data URLs, when image input is on. GIF, animated WebP and other formats get a
400 that names the image. See [[Images]].

## Tool calls

Work as with OpenAI: `tools` in, `tool_calls` out, streamed or not, several in one answer, arguments in the types the
tool's schema asks for. In a stream, each call arrives in one piece when it is complete.

- `tool_choice`: `auto`, `none`, `required` or a named function.
- `parallel_tool_calls: false` gives one call at a time.
- Text that is not a complete, well-formed call to one of your tools comes back as text.

## Reasoning

Comes back as `reasoning_content`. Clients that send it back with the history keep the model's reasoning in the
conversation, as the model expects, and later turns have less to read again.

## Long prompts and streaming

A stream answers at once and sends a comment line every 10 seconds while the prompt is read, so clients do not time out.
Without `stream`, set a long timeout: **60K tokens take about a minute to read.**

## Text stays text

Control tokens such as `<|im_end|>` inside a message, a file or a tool result are read as ordinary characters, so they
cannot end a message or pose as another one. Only `/v1/completions`, which takes raw prompts, still reads them as control
tokens.

## Not supported

`n` above 1, `logprobs`, `response_format` (ignored).

## A minimal request

```bash
curl -s http://127.0.0.1:8094/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages": [{"role": "user", "content": "Say hello."}], "max_tokens": 32}' \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["choices"][0]["message"]["content"])'
```

With an API key, add `-H 'Authorization: Bearer KEY'`.

## Errors

Errors come back in the OpenAI format, with a `code` where it helps: `invalid_request`, `invalid_json`, `invalid_api_key`,
`context_length_exceeded`, `model_loading`, `stopping`, `not_found`.

A prompt that is too long gets HTTP 400 (`context_length_exceeded`), also for streamed requests. An answer that reaches the
end of the context stops with `finish_reason: "length"`.

## Several cards

One port serves every card. A conversation goes back to the card that last served it; if that card is busy, the
conversation is handed to a free card and continues there. The answer is the same either way. See [[Several cards]].

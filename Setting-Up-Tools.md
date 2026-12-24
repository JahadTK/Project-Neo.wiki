# Setting up tools

How to point Claude Code, Codex CLI and the official SDKs at Neo. What Neo supports of each API is on [[API]].

| | address | key |
| --- | --- | --- |
| OpenAI-compatible programs, Codex CLI | `http://127.0.0.1:8094/v1` | `Authorization: Bearer KEY` |
| Claude Code, Anthropic's SDKs | `http://127.0.0.1:8094`, **without** `/v1` | `x-api-key: KEY` or `Authorization: Bearer KEY` |

- On another computer, use the server's network address; the server must be open to the network ([[Configuration]]).
- Without an API key on the server, any text will do as the key. Many clients insist on one.
- Programs that read the model list find the context, the reasoning levels, tools and image input by themselves
  ([since 0.11.0](API#the-model-list)).
- **The model's name** chooses the model since 1.0.0, for example `qwen4-35b-a3b-iq3_xxs`; `./neo models` lists the names. With one model loaded any name will do, also
  the `qwen4-35b-a3b` used below: a name Neo does not know goes to the model that was loaded first. See [[Models]].
- An agent program can give its helpers another model than itself, if both are loaded or `load_on_request` is on.

**Agents need context.** Their instructions and tools stand at the start of every prompt, and files and tool results fill the rest. If
a session is summarized too often, give it more: `./neo load ista 0 --context 128K --switch`, or "Change" on the web page. A longer
context costs system memory, not speed ([[Long conversations]]).

**Send the reasoning back.** Between tool calls, an agent program should return each assistant message with the `reasoning_content` it came with (`reasoning` works too).
The model then still knows what it had thought, and Neo has only the new text to read. A program that drops it makes the model start its thinking over, and Neo reads the
last answer again each time.

**Several agents on one card** wait for each other unless you turn on [[Several conversations]], and even then they gain little.

## Claude Code

Neo 0.10.0 was tested with Claude Code 2.1.310: sessions with edits, its tool search, and a context that fills up. Earlier
versions of Neo do not work with it. Anthropic itself does not support Claude Code with other models.

In the shell that starts it:

```bash
export ANTHROPIC_BASE_URL=http://127.0.0.1:8094
export ANTHROPIC_API_KEY=none                          # or the server's key
export ANTHROPIC_MODEL=qwen4-35b-a3b
export ANTHROPIC_DEFAULT_HAIKU_MODEL=qwen4-35b-a3b     # what it uses in the background
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=65536            # Neo's context (./neo config context)
claude
```

To keep them, put the same names under `"env"` in `~/.claude/settings.json`. Claude Code asks once whether it may use the key.

**The context size.** Claude Code does not know the model, so it assumes a window: 200,000 tokens in the version tested, and one
million since 2.1.323, according to its documentation. With a smaller context in Neo it does not summarize in time. Two things help:

- `CLAUDE_CODE_MAX_CONTEXT_TOKENS` tells it the real size. This is Claude Code's documented setting for a model it does not know; it
  was not part of our test;
- without it, Neo refuses the prompt that no longer fits, in the words Claude Code looks for ("prompt is too long"). It then
  summarizes the conversation and goes on. This was tested.

**What does not work:**

- **Claude Code's web search.** It runs on Anthropic's servers; Neo has nothing like it and refuses the request with a message that says so;
- **PDF files** sent as documents. Plain text and images (with image input on, [[Images]]) work;
- anything else that Anthropic's servers do for a client, such as MCP connections made by the API (`mcp_servers`) or code execution. Tools
  that Claude Code runs itself are ordinary tools.

In a session of 22 turns with edits, a request read 55 new tokens (the median) and reused 99% of its prompt.

## Codex CLI

Tested with Codex CLI 0.178.0, which uses the [Responses API](API#responses-api). In `~/.codex/config.toml`:

```toml
model = "qwen4-35b-a3b"
model_provider = "neo"
model_context_window = 65536          # Neo's context (./neo config context)

[model_providers.neo]
name = "Project Neo"
base_url = "http://127.0.0.1:8094/v1"
wire_api = "responses"
# env_key = "NEO_API_KEY"             # only if the server has an API key: the variable that holds it
```

- **Set `model_context_window` to Neo's context, and change it when you change that.** Codex assumes 272,000 tokens for a model it
  does not know. With the right number it summarizes the conversation before the context is full and goes on. Without it, the session ends
  with "Codex ran out of room in the model's context window".
- `model_reasoning_effort` (`none`, `low`, `high`, `xhigh`) is Neo's reasoning effort. Unset, the server's default applies.
- `show_raw_agent_reasoning = true` shows the model's reasoning, which Codex hides otherwise.
- Codex says once that it has no metadata for the model. That is harmless.
- Codex offers web search to every model. Neo has none and does not tell the model of it; `web_search = "disabled"` stops Codex from
  offering it.

In a session each request reads only what is new, also after `codex exec resume`. The request for a summary is the exception: it comes
without the tools, which stand at the start of the prompt, so the conversation is read once more.

## The OpenAI SDKs

Tested with the Python package 3.71 and the Node package 7.76: chat completions and the Responses API, tool calls, structured output and
streams.

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8094/v1", api_key="none")

r = client.responses.create(model="neo", input="Name three primes above 100.")
print(r.output_text)

c = client.chat.completions.create(model="neo", messages=[{"role": "user", "content": "Say hello."}],
                                   reasoning_effort="low")
print(c.choices[0].message.content)
```

```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://127.0.0.1:8094/v1", apiKey: "none" });
const r = await client.responses.create({ model: "neo", input: "Name three primes above 100." });
console.log(r.output_text);
```

Neo's own fields (`top_k`, `min_p`, `loop_guard`) go into `extra_body` in Python.

**OpenAI's Agents SDK** (tested with 0.27.0) takes such a client. Turn its tracing off: it would send traces to OpenAI.

```python
from agents import Agent, AsyncOpenAI, Runner, set_default_openai_client, set_tracing_disabled
set_tracing_disabled(True)
set_default_openai_client(AsyncOpenAI(base_url="http://127.0.0.1:8094/v1", api_key="none"))
print(Runner.run_sync(Agent(name="Helper", model="neo"), "Name three primes above 100.").final_output)
```

**The Vercel AI SDK** works with `createOpenAI` of `@ai-sdk/openai`, which uses the Responses API by default:

```js
import { createOpenAI } from "@ai-sdk/openai";
import { generateText } from "ai";
const neo = createOpenAI({ baseURL: "http://127.0.0.1:8094/v1", apiKey: "none" });
const { text } = await generateText({ model: neo("neo"), prompt: "Name three primes above 100." });
```

## The Anthropic SDKs

Tested with Anthropic's Python and Node SDKs, their tool runners included.

```python
import anthropic
client = anthropic.Anthropic(base_url="http://127.0.0.1:8094", api_key="none")
m = client.messages.create(model="neo", max_tokens=4000, thinking={"type": "adaptive"},
                           messages=[{"role": "user", "content": "Name three primes above 100."}])
print(next(b.text for b in m.content if b.type == "text"))
```

**The model reasons only if the request has a `thinking` field** (since 0.10.0; see [Reasoning in the Messages API](API#reasoning-in-the-messages-api)). Reasoning counts
against `max_tokens`, so leave room for it.

## Long prompts

A prompt of 60K tokens takes about a minute to read. A stream shows signs of life during that time; a request without `stream` is silent until
the whole answer is ready, so give it a long timeout or use a stream.

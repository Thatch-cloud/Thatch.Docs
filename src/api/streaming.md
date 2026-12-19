# Streaming and long requests

Most calls to `POST /v1/chat/completions` return in seconds. Long outputs, large image inputs and busy periods can take minutes. This page is the one place that describes how the API behaves for those calls, and how to write a client that handles them.

## How to stream

Add `"stream": true` to the request body. The response is a Server-Sent Events (SSE) stream with `Content-Type: text/event-stream`.

```bash
curl -N https://api.thatch.cloud/v1/chat/completions \
  -H "Authorization: Bearer $THATCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model-id>",
    "stream": true,
    "stream_options": { "include_usage": true },
    "messages": [{ "role": "user", "content": "Write a short poem." }]
  }'
```

`-N` stops curl buffering the output so you see each event as it arrives.

## The event format

Each event is one `data:` line followed by a blank line. The payload is a JSON `chat.completion.chunk`, in the same shape the OpenAI API uses:

```
data: {"id":"...","object":"chat.completion.chunk","model":"...","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"...","object":"chat.completion.chunk","model":"...","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: [DONE]
```

- Join every `choices[0].delta.content` to build the answer.
- A model that returns its reasoning sends it in `choices[0].delta.reasoning_content`. The same text is also present as `delta.reasoning`. Keep the two streams of text apart: the reasoning is not part of the answer.
- The stream always ends with the line `data: [DONE]`. Treat it as the end of the stream, including after an error.

### Usage

Token usage is sent only if you ask for it. Set `"stream_options": { "include_usage": true }` and the final chunk before `[DONE]` has an empty `choices` array and a `usage` object. Set `"continuous_usage_stats": true` in `stream_options` as well to get a running `usage` on every chunk. Without these options, no `usage` appears in the stream.

### Keep-alive lines

While the model has nothing to send, for example while it reads a large input, the API writes a comment line:

```
: keep-alive
```

By default this is every 5 seconds of silence. A line that starts with `:` is a comment in the SSE format, and every SSE client ignores it. They exist so that proxies and clients do not close a connection they think is idle. If you parse the stream yourself, skip any line that starts with `:`.

## Errors after the stream has started

The HTTP status line is sent before the answer, so a failure part way through cannot change it: the response is still `200`. The failure arrives in the stream as an event whose JSON has a top-level `error` object instead of `choices`:

```
data: {"error":{"message":"...","type":"backend_unavailable","code":"backend_unavailable"},"request_id":"..."}

data: [DONE]
```

Treat any event with an `error` key as the end of the call, discard or flag the partial answer, and retry if appropriate. Quote the `request_id` if you contact [support](../support/contact.md). Failures that happen before the stream starts, such as a bad key or a malformed request, come back as an ordinary HTTP error: see [Errors](errors.md).

## Calls that are not streamed

A call without `"stream": true` returns one JSON document when the answer is complete. If the answer takes longer than 15 seconds, the API keeps the connection alive in this way:

1. After 15 seconds with no answer ready, it sends the response head: status `200`, `Content-Type: application/json` and the header `x-thatch-status-deferred: true`.
2. It then writes a single space character every 15 seconds. Leading whitespace is allowed in JSON, so a normal JSON parser reads the body unchanged.
3. When the answer is ready, the JSON document follows.

Because the `200` is sent before the outcome is known, a failure after that point also arrives with status `200`, and the body is an error document of the form `{"error": {...}}`. When the response carries `x-thatch-status-deferred: true`, do not trust the status code alone: parse the body, and treat a top-level `error` key as a failure. A request that fails within the first 15 seconds returns its real HTTP status, as described in [Errors](errors.md).

## How long a request can run

A non-streamed call is ended with an error if it has not finished within 1780 seconds, just under 30 minutes, of arriving. A call that cannot finish in that time should be sent as a stream.

## Client timeouts

- Set a whole-call deadline of at least 10 minutes (600 seconds), and more for very large inputs. A shorter deadline cuts off calls that are working normally.
- If your client has a separate idle or read timeout, set it above 30 seconds. The API sends something at least every 15 seconds on a call that is still working: a space on a non-streamed call, a keep-alive comment or data on a stream.
- If a call times out on your side, raise the deadline rather than retrying straight away.
- Some hosting platforms, such as serverless functions, limit how long any request can run. If your code runs on one, the platform limit applies whatever you set here.

## When to stream

Stream when:

- the output is long;
- the input includes large images or many pages, because reading them takes time before the first token;
- the call could come near a deadline you do not control, such as a proxy, a gateway or a platform limit.

With a stream your client sees data and keep-alive lines within seconds and can show progress. A non-streamed call is simpler when answers are short and your deadline is generous.

## Structured output and streaming

A request with `response_format` of type `json_schema` can be streamed. The JSON document arrives in pieces across many chunks, so do not parse the pieces. Join every `delta.content`, wait for the stream to finish (`finish_reason` set, then `data: [DONE]`), and parse the joined text once. If an `error` event arrives first, there is no valid document.

## Examples

### Python

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.thatch.cloud/v1",
    api_key=os.environ["THATCH_API_KEY"],
    timeout=600.0,
)

stream = client.chat.completions.create(
    model="<model-id>",
    messages=[{"role": "user", "content": "Write a short poem."}],
    stream=True,
    stream_options={"include_usage": True},
)

answer = []
for chunk in stream:
    if chunk.usage:
        print("\nusage:", chunk.usage)
    if not chunk.choices:
        continue
    delta = chunk.choices[0].delta
    if delta.content:
        answer.append(delta.content)
        print(delta.content, end="", flush=True)

text = "".join(answer)
```

The SDK skips keep-alive lines for you, and raises an error when an error event arrives.

### Node.js

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.thatch.cloud/v1",
  apiKey: process.env.THATCH_API_KEY,
  timeout: 600_000,
});

const stream = await client.chat.completions.create({
  model: "<model-id>",
  messages: [{ role: "user", content: "Write a short poem." }],
  stream: true,
  stream_options: { include_usage: true },
});

let text = "";
for await (const chunk of stream) {
  if (chunk.usage) console.log("\nusage:", chunk.usage);
  const delta = chunk.choices[0]?.delta;
  if (delta?.content) {
    text += delta.content;
    process.stdout.write(delta.content);
  }
}
```

### curl

See [How to stream](#how-to-stream) above. To read only the answer text, with `jq` installed:

```bash
curl -sN https://api.thatch.cloud/v1/chat/completions \
  -H "Authorization: Bearer $THATCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<model-id>","stream":true,"messages":[{"role":"user","content":"Hello"}]}' \
  | grep --line-buffered '^data: {' | sed -u 's/^data: //' \
  | jq --unbuffered -rj '.choices[0].delta.content // empty'
```

# Worked Example: Flask Async Streaming TypeError

Condensed from the original repo's `filled_prompt_example_and_response.py`. Shows the expected output shape when the skill is active.

**Error:** `TypeError: 'function' object is not iterable` at Werkzeug response middleware, triggered by clicking "Start Interview".

**Use case:** Flask app serving a business-interview chatbot, streaming responses from an async model.

---

<predictions>
1. Async generator not instantiated — `generate()` is async but `stream_with_context()` expects a sync iterable.
2. Flask route declared `async def` but Flask doesn't natively support async route handlers.
3. `process_user_message()` is async, but it's being iterated in a sync `for` loop inside `generate()`.
4. Missing `await` in the async chain.
5. `Response(...)` wrapping a coroutine instead of an iterator.
</predictions>

<scratchpad>
The traceback points to Werkzeug iterating the response body. Prediction 1 and 3 both point at the same root cause: sync/async mismatch at the streaming boundary. Prediction 4 is symptomatic. Prediction 5 is the surface-level failure. The real architectural issue is Prediction 2 — Flask is sync-only, so wrapping async generators is structurally broken. Predictions 1/3 are the *mechanism* of the failure; Prediction 2 is the *root cause*.
</scratchpad>

<problematic_code>
```python
# app.py:42-49
@app.route('/api/chat', methods=['POST'])
def chat():
    user_message = request.json['message']
    def generate():
        for chunk in process_user_message(user_message):  # async gen, sync for
            yield chunk
    return Response(stream_with_context(generate()), content_type='text/plain')
```
</problematic_code>

<step_by_step_reasoning>
1. Error surfaces at WSGI response iteration → streaming-time failure, not route registration.
2. Traceback says "'function' object is not iterable" → something unawaited is reaching the iterator protocol.
3. `process_user_message` is `async def` → calling it returns a coroutine, not an iterable.
4. `for chunk in <coroutine>` cannot work — Python raises TypeError.
5. Even if we fixed just that line, Flask's sync WSGI layer still can't drive an async generator.
6. Correct fix is framework-level: switch to Quart (Flask-compatible async) or make everything sync.
</step_by_step_reasoning>

<explanation>
Flask is synchronous. WSGI drives the response by calling `next()` on an iterable. An `async def` function returns a coroutine object that is only iterable via `async for` / `await`. When WSGI tries to iterate it, Python raises TypeError. The fix is to either (a) adopt an ASGI framework like Quart that speaks async natively, or (b) remove async from this path entirely. The example repo recommends (a).
</explanation>

<debug_instructions>
1. Install Quart: `pip install quart quart-cors hypercorn`
2. Replace Flask imports with Quart equivalents.
3. Make the route `async def chat()` and `await request.get_json()`.
4. Change inner `generate()` to `async def` and use `async for`.
5. Drop `stream_with_context` — Quart handles streaming natively.
6. Swap `app.run()` for `hypercorn.asyncio.serve(app, config)`.
7. Restart, click "Start Interview", verify streaming in Network tab.

**Corrected:**
```python
@app.route('/api/chat', methods=['POST'])
async def chat():
    data = await request.get_json()
    async def generate():
        async for chunk in process_user_message(data['message']):
            yield chunk
    return Response(generate(), content_type='text/plain')
```

**Replaced:**
```python
@app.route('/api/chat', methods=['POST'])
def chat():
    user_message = request.json['message']
    def generate():
        for chunk in process_user_message(user_message):
            yield chunk
    return Response(stream_with_context(generate()), content_type='text/plain')
```
</debug_instructions>

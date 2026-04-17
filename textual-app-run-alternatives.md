# Alternatives to `App.run()` in Textual

## 1. `App.run_async()` — Existing async context

Use when you already have an asyncio event loop (Jupyter, FastAPI, etc.).  
`App.run()` is just a thin sync wrapper around this method.

**File**: `src/textual/app.py:2189`

```python
async def main():
    app = MyApp()
    result = await app.run_async()

asyncio.run(main())
```

## 2. Inline mode — Below the prompt, no full-screen takeover

Renders the app below the current terminal prompt instead of going full-screen. Unix only.  
Use `inline_no_clear=True` to preserve the output after the app exits.

```python
app.run(inline=True)
app.run(inline=True, inline_no_clear=True)
```

CSS supports the `:inline` pseudo-selector for mode-specific styling.

## 3. `App.run_test()` — Headless with programmatic `Pilot` control

Async context manager that runs the app headless and returns a `Pilot` object for programmatic interaction. Primarily for testing, but also useful for automation.

**File**: `src/textual/app.py:2102`

```python
async with app.run_test() as pilot:
    await pilot.click("#my-button")
    await pilot.press("enter")
    assert app.query_one(Label).text == "expected"
```

### Pilot methods

| Method | Description |
|--------|-------------|
| `await pilot.press(*keys)` | Simulate keypresses |
| `await pilot.click(selector)` | Simulate mouse click |
| `await pilot.hover(selector)` | Hover over a widget |
| `await pilot.resize_terminal(w, h)` | Resize the terminal |
| `await pilot.wait_for_animation()` | Wait for animations |
| `await pilot.exit(result)` | Exit the app |

## 4. Headless mode — No terminal output

Runs the full message loop but produces no visible output. Useful for CI/CD or background processing.

```python
app.run(headless=True)
```

## 5. `auto_pilot` callback — Scripted interaction

Pass an async coroutine that receives a `Pilot` and drives the app automatically.

```python
async def my_script(pilot):
    await pilot.press("tab", "enter")
    await pilot.exit("done")

app.run(auto_pilot=my_script)
```

## 6. `App.suspend()` — Temporarily yield the terminal

Context manager that pauses the app and returns terminal control (e.g., to launch an external editor), then resumes. Unix and Windows only; not supported on Textual Web.

**File**: `src/textual/app.py:4687`

```python
with self.suspend():
    os.system("vim file.txt")
```

## Comparison

| Method | Full-screen? | Async? | Use case |
|--------|-------------|--------|----------|
| `run()` | Yes | No (sync wrapper) | Standard entry point |
| `run_async()` | Yes | Yes | Existing event loop |
| `run(inline=True)` | No | No | CLI tools, below-prompt UI |
| `run(headless=True)` | No output | No | CI/CD, background |
| `run_test()` | No output | Yes | Testing, automation |
| `run(auto_pilot=...)` | Yes | No | Scripted interaction |

> **Note**: All approaches still use the `App` class and its message loop. There is no way to use Textual widgets completely standalone outside of an `App`.

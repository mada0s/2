# CLAUDE.md — AI Assistant Guide for `tg-chat`

## Project Overview

`tg-chat` is a Rust WebAssembly library that runs as a serverless function on the [flows.network](https://flows.network/) platform. It acts as a Telegram bot that routes user messages through OpenAI's Assistants API and returns responses. The entire application is a single Rust source file compiled to a `cdylib` (WASM) target.

## Repository Structure

```
/
├── Cargo.toml        # Package manifest and dependencies
├── LICENSE           # Apache License 2.0
├── README.md         # User-facing deployment guide
└── src/
    └── lib.rs        # All application logic (single source file, ~150 lines)
```

## Key Concepts

### Platform: flows.network (WASI)
This project targets the flows.network serverless platform, not a standard server or desktop. All dependencies are WASI-compatible variants:
- `tokio_wasi` instead of `tokio`
- `async-openai-wasi` instead of `async-openai`

The crate type is `cdylib`, which compiles to a WebAssembly shared library. Do not switch to standard async runtimes or crate types.

### Entry Points
There are two special entry points defined in `src/lib.rs`:
- **`on_deploy()`** — marked `#[no_mangle]` and `#[tokio::main(flavor = "current_thread")]`; called once when the function is deployed. It initializes logging and registers the Telegram update listener.
- **`handler(update)`** — marked `#[update_handler]`; called on every incoming Telegram message. Handles the full request/response cycle.

### State Management
Thread IDs are persisted per Telegram chat using `store-flows`, a key-value store provided by the platform:
- Key: `chat_id.to_string()`
- Value: OpenAI thread ID (string)
- A `/restart` command deletes the stored thread and creates a fresh one on the next message.

### Environment Variables
All secrets are injected as environment variables at runtime (configured in the flows.network UI):

| Variable | Description |
|---|---|
| `telegram_token` | Telegram Bot API token from @BotFather |
| `ASSISTANT_ID` | OpenAI Assistant ID (prefix: `asst_`) |
| `OPENAI_API_KEY` | OpenAI API key (used implicitly by `async-openai-wasi`) |

## Core Logic: `run_message()`

The main OpenAI interaction loop in `src/lib.rs:86`:
1. Creates a message in the existing thread
2. Creates a run against the configured assistant
3. Polls up to 5 times (8-second intervals, 40s max) for run completion
4. On completion, fetches the latest message and returns its text content
5. On timeout or non-successful status, returns a descriptive error string

## Development Conventions

### Code Style
- Standard Rust formatting (`rustfmt` defaults — no custom config)
- No linter config; use `cargo clippy` for checks
- Error handling is minimal (uses `.unwrap()` and `panic!()` throughout) — this is intentional for this example-level project; do not introduce complex error-handling layers without good reason

### No Tests
There are currently no tests. The platform's own execution environment is the primary way to validate behavior. If adding tests, they would need to mock the platform SDKs (`tg-flows`, `store-flows`, `flowsnet-platform-sdk`).

### Single File Rule
All logic lives in `src/lib.rs`. Keep it this way unless the file grows substantially. Do not split into modules unless complexity clearly warrants it.

### Dependencies
- Only add WASI-compatible crate variants when introducing new async or I/O dependencies
- Prefer crates already in the flows.network ecosystem when available
- `Cargo.lock` is git-ignored (standard for libraries)

## Build & Check Commands

```bash
# Check for compilation errors (fast)
cargo check

# Full build (produces .wasm in target/)
cargo build

# Lint
cargo clippy

# Format
cargo fmt
```

Deployment is done via the flows.network web UI — there is no local deployment script.

## What NOT to Change

- The `crate-type = ["cdylib"]` in `Cargo.toml` — required for WASM compilation
- The `#[no_mangle]` attribute on `on_deploy` — required by the platform ABI
- The `flavor = "current_thread"` on the tokio runtime — required for WASI single-threaded execution
- WASI-specific dependency variants (`tokio_wasi`, `async-openai-wasi`)

# Static Inspection Findings

## 1) `execute` uses mutable default arguments for `locals` and `globals`
Using `{}` as default values in `execution/safe_execution_util.py::execute` can leak state across calls and produce non-deterministic behavior if those dicts are mutated by executed programs.

:::task-stub{title="Replace mutable defaults in execute()"}
1. Change `execute(..., locals: Dict[str, Any] = {}, globals: Dict[str, Any] = {}, ...)` to use `None` defaults.
2. Inside `execute`, normalize with `locals = {} if locals is None else locals` and `globals = {} if globals is None else globals`.
3. Add/adjust typing annotations to `Optional[Dict[str, Any]]` for both parameters.
4. Add a focused unit test that calls `execute` multiple times and verifies no cross-call state leakage from defaults.
:::

## 2) `check_correctness` passes incompatible arguments to `unsafe_execute`
`execution/safe_execution_util.py::check_correctness` creates a process with `target=unsafe_execute, args=(code, timeout, result)`, but `unsafe_execute` expects `(check_program, globals_, locals_, timeout, result, stdi_str, ...)`. This mismatch will fail at runtime and makes the helper unreliable.

:::task-stub{title="Fix check_correctness() process invocation"}
1. Update `check_correctness` to pass all required positional arguments to `unsafe_execute` in the correct order.
2. Decide whether `result` should be a `manager.dict()` or keep current `manager.list()`; align downstream consumption accordingly.
3. Add a regression test that runs a trivial passing snippet and verifies `passed=True` output format.
4. Add a regression test for timeout path to verify deterministic `"timed out"` behavior.
:::

## 3) Global `tracing_local_list` can accumulate state across calls
`execution/program_tracing.py` defines `tracing_local_list` at module scope and reuses it in `get_function_final_state` without clearing or scoping per request. This can contaminate traces between invocations.

:::task-stub{title="Isolate tracing state per invocation"}
1. Remove reliance on module-global `tracing_local_list` for request-local traces.
2. Initialize a fresh list inside `get_function_final_state` and inject it into execution globals for that invocation.
3. Refactor `record_state` to close over the per-call list (or accept explicit sink) instead of appending to a global.
4. Add a test that runs `get_function_final_state` twice and asserts second result does not contain first run trace entries.
:::

## 4) Duplicate typing imports reduce readability and increase maintenance overhead
`execution/program_tracing.py` imports `List`, `Dict`, and `Any` from `typing` twice using separate lines, which is minor but noisy and error-prone when maintaining imports.

:::task-stub{title="Deduplicate typing imports in program_tracing.py"}
1. Collapse duplicate `typing` imports into a single canonical import statement.
2. Run formatting/linting used by the repo to keep import ordering/style consistent.
3. Confirm no unused imports remain after cleanup.
:::

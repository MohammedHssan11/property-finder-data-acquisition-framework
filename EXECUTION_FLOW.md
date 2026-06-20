# End-to-End Execution Flow

<div align="center">
  <img src="diagrams/02-execution-flow.png" alt="Execution Flow" width="100%">
</div>

## Step-by-Step Lifecycle

1. **CLI (`cli.py` / `multi_runner.py`)**
   The user triggers the job, providing `country` (e.g., `eg`) and `category` (e.g., `properties`) arguments.
   
2. **Orchestrator (`runner.py`)**
   The runner initializes the runtime environment, loading any existing checkpoints to determine the starting offset.

3. **Pagination (`paginator.py`)**
   Calculates the total pages available. Begins iterating `for page in range(start, end)`.

4. **URL Builder (`url_builder.py`)**
   Constructs the heavily parameterized Next.js backend API URLs required to bypass standard HTML delivery.

5. **HTTP Client (`http_client.py`)**
   Executes the request. 
   - **On 200 OK**: Passes the response to the Parser.
   - **On Failure**: Triggers Exponential Backoff and Jitter loops to bypass rate limits.

6. **Parser (`parser.py`)**
   Initiates DFS traversal over the JSON blob, isolating the `listings` or `projects` arrays.

7. **Validation**
   Executes edge-level rules (e.g., `suspicious_low` detection based on size-to-price ratios).

8. **Storage (`writer.py`)**
   Appends the sanitized, normalized property dictionary directly to the local JSONL flat-file.

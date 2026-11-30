---
name: code-example-patterns
description: "Code example pattern library for technical documentation. Referenced by the doc-writer agent when writing code examples and tutorials. Use for requests such as 'code example patterns' or 'write tutorial code'. Note: actually compiling code or running tests is out of scope."
---

# Code Example Patterns — Code Example Pattern Library

Patterns that raise the quality of the code examples the doc-writer agent includes in technical documents.

## 5-Part Example Structure

```
1. State the goal — "This code does X"
2. Prerequisites — libraries, environment variables, configuration
3. Core code — minimal working example
4. Output — expected output
5. Extension points — "Next, you can do Y"
```

## Good vs. Bad Examples

**Bad example** (no context):
```python
result = client.process(data)
```

**Good example** (self-contained):
```python
# pip install example-sdk
from example_sdk import Client

client = Client(api_key="your-api-key")
data = {"name": "test", "value": 42}
result = client.process(data)
print(result.status)  # "success"
```

## Style Guide by Language

### Python
- Import order: standard library → third-party → local
- Include type hints (3.10+)
- Docstrings: Google style (Args, Returns, Raises)
- Use f-strings; avoid format()

### TypeScript
- Use ESM imports (avoid require)
- Use async/await (avoid Promise chaining)
- Declare interfaces/types explicitly
- Handle errors with try/catch

### cURL
- Use line continuations (\) for readability
- Keep sensitive values in environment variables
- Include the expected response as a comment

## Tutorial Code Organization Patterns

### Pattern 1: Progressive Build
```
Step 1: Minimal working code
Step 2: Add input handling
Step 3: Add error handling
Step 4: Externalize configuration
Step 5: Production-ready code
```
At each step, **highlight only the changes** and abbreviate existing code with `...`.

### Pattern 2: Problem–Solution Pairs
```markdown
#### Problem: [specific problem description]
#### Solution: [solution with code]
```

### Pattern 3: Comparison Table
| Approach | Pros | Cons | Code |
|----------|------|------|------|
| Synchronous | Simple | Blocking | `result = fetch()` |
| Asynchronous | Performance | Complex | `result = await fetch()` |

## Code Comment Rules

| Rule | Description |
|------|-------------|
| WHY comments | Explain *why* it's written this way |
| No WHAT comments | Let the code itself say *what* |
| Comment language | Match the document's language (e.g., Korean comments in Korean docs) |
| No TODOs | Examples must not be incomplete |
| Explain hardcoding | Add an "In a real environment..." comment |

## Handling Sensitive Information

```python
# Correct: environment variable
api_key = os.environ["API_KEY"]

# Placeholder for documentation
api_key = "your-api-key-here"  # replace with your real key
```

## Quality Checklist

| Item | Standard |
|------|---------|
| Self-contained | Copy-paste works from imports through execution |
| Error handling | Includes try/catch |
| Type information | Types stated for variables/parameters/return values |
| Output | Expected output included |
| Sensitive data | No hardcoded secrets |
| Versions | Language/library versions stated |

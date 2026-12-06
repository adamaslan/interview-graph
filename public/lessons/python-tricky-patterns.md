# Tricky Python patterns: 25 ideas from a small API

The 25 trickiest Python ideas from a small price-comparison API with an optional AI step, written as general patterns. It connects each idea to the matching Python Day 1 sections and the Python fundamentals nodes in the graph. Nothing here is specific to one codebase. Every snippet is small, generic and runnable on its own with plain Python 3 (no packages). The output shown is what it printed when run.

Python Day 1 is [here](python-day1.html). Node names below match the Python fundamentals nodes in the graph.

## 1. Try several fallbacks in order

Loop over a list of options, try each one, and move to the next when a call fails. *Why it is tricky:* You must treat a broken credential differently from a flaky service, and still return something sensible when every option fails.

Graph nodes: try / except / else / finally, Retries with backoff and idempotency

Run it and see:

```python
def flaky(name):
    if name == "a":
        raise ConnectionError("a is down")
    if name == "b":
        raise PermissionError("b rejects our key")
    return f"answer from {name}"

def first_working(options):
    errors = []
    for name in options:
        try:
            return flaky(name), errors
        except (ConnectionError, PermissionError) as exc:
            errors.append(f"{name}: {type(exc).__name__}")
    return None, errors

print(first_working(["a", "b", "c"]))
print(first_working(["a", "b"]))
```

Output:

```text
('answer from c', ['a: ConnectionError', 'b: PermissionError'])
(None, ['a: ConnectionError', 'b: PermissionError'])
```

## 2. Allow-lists instead of trust

Only accept values that pass a fixed rule, such as a required name suffix, even for values set by an override. *Why it is tricky:* A safety rule that lives in one place is hard to bypass. The same rule copied across the code is easy to forget.

Graph nodes: Enum for closed sets, assert: invariants, not validation

Run it and see:

```python
ALLOWED_SUFFIX = ":free"

def pick_model(requested, default="demo-model:free"):
    # One rule, in one place. Overrides go through it too.
    return requested if requested and requested.endswith(ALLOWED_SUFFIX) else default

print(pick_model("big-model:free"))
print(pick_model("big-model"))      # rejected, falls back
print(pick_model(None))
```

Output:

```text
big-model:free
demo-model:free
demo-model:free
```

## 3. Config list with a built-in backup, de-duplicated in order

Read a saved list when it exists, otherwise use a built-in default, then remove duplicates while keeping the order. *Why it is tricky:* A missing or broken file has to be ignored on purpose, and plain set() would lose the order.

Practice in Day 1: [Script 3: recent unique items](python-day1.html#script-3-recent-unique-items)

Graph nodes: dict: ordered hash table, EAFP vs LBYL

Run it and see:

```python
import json
from pathlib import Path

DEFAULT = ["milk", "eggs", "milk", "bread"]

def load_items(path):
    try:
        data = json.loads(Path(path).read_text())
        items = data if isinstance(data, list) and data else DEFAULT
    except (OSError, json.JSONDecodeError):
        items = DEFAULT              # missing or broken file is ignored on purpose
    return list(dict.fromkeys(items))  # de-duplicate, keep first-seen order

print(load_items("/no/such/file.json"))
print(list(set(DEFAULT)))  # set() alone gives no order guarantee
```

Output:

```text
['milk', 'eggs', 'bread']
['bread', 'milk', 'eggs']
```

## 4. A time budget for a whole sequence of calls

Give the whole walk one overall limit, not only a limit per call. *Why it is tricky:* A limit per call can add up to a very long wait. You also have to decide what happens to work cancelled halfway.

Graph nodes: Timeouts and cancellation, asyncio: one thread, one loop

Run it and see:

```python
import asyncio

async def call(name, seconds):
    await asyncio.sleep(seconds)
    return name

async def walk():
    done = []
    for name, secs in [("a", 0.1), ("b", 0.1), ("c", 5)]:
        done.append(await call(name, secs))
    return done

async def main():
    try:
        print(await asyncio.wait_for(walk(), timeout=0.5))  # one budget for the whole walk
    except asyncio.TimeoutError:
        print("budget used up; the slow call was cancelled")

asyncio.run(main())
```

Output:

```text
budget used up; the slow call was cancelled
```

## 5. A step that never raises

Return a result plus a reason instead of raising, so the caller can always fall back to a plain default. *Why it is tricky:* Every caller depends on the two-part return shape, and the reason text often reaches the user.

Graph nodes: The exception hierarchy, None and sentinels

Run it and see:

```python
def safe_summary(text):
    """Never raises. Returns (result, reason)."""
    try:
        if not text.strip():
            return "no summary", "empty input"
        return text.split(".")[0] + ".", "ok"
    except Exception as exc:
        return "no summary", f"failed: {type(exc).__name__}"

print(safe_summary("Cheap and close. Also open late."))
print(safe_summary("   "))
print(safe_summary(None))
```

Output:

```text
('Cheap and close.', 'ok')
('no summary', 'empty input')
('no summary', 'failed: AttributeError')
```

## 6. Sorting errors into kinds

Treat a rejected credential, a rate limit, a server error, a network error and an empty reply as different cases. *Why it is tricky:* Retrying the wrong kind wastes time. Giving up on the wrong kind throws away a good option.

Graph nodes: TypeError vs ValueError (and friends), The exception hierarchy

Run it and see:

```python
class AuthError(Exception): pass
class RateLimit(Exception): pass
class ServerError(Exception): pass

RETRYABLE = (RateLimit, ServerError)

def attempt(i):
    errors = [RateLimit("slow down"), ServerError("500"), None]
    if errors[i]:
        raise errors[i]
    return "ok"

for i in range(3):
    try:
        print(i, attempt(i))
    except RETRYABLE as exc:
        print(i, "retry later:", type(exc).__name__)
    except AuthError:
        print(i, "give up on this option")
```

Output:

```text
0 retry later: RateLimit
1 retry later: ServerError
2 ok
```

## 7. Keeping secrets out of logs and responses

Read a secret from the environment only, and log only the kind of failure. *Why it is tricky:* Code that builds messages and writes logs is exactly where a secret leaks by accident.

Graph nodes: Configuration through os.environ, logging, not print

Run it and see:

```python
import logging, os
logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("demo")

os.environ["DEMO_API_KEY"] = "sk-secret-123"   # normally set outside the code

def call_service():
    key = os.environ.get("DEMO_API_KEY")
    if not key:
        raise RuntimeError("missing key")
    raise ConnectionError(f"failed with key {key}")  # the bug: message holds the secret

try:
    call_service()
except Exception as exc:
    log.error("call failed: %s", type(exc).__name__)  # log the kind only, never str(exc)
```

Output:

```text

```

## 8. Distance between two coordinates

Compute great-circle distance with the haversine formula. *Why it is tricky:* The math is dense, and a clamp is needed so rounding error cannot break the inverse sine.

Graph nodes: Numbers: int, float, Decimal, Operators: /, //, %, **

Run it and see:

```python
from math import radians, sin, cos, asin, sqrt

def haversine_miles(lat1, lon1, lat2, lon2):
    dlat, dlon = radians(lat2 - lat1), radians(lon2 - lon1)
    a = sin(dlat / 2) ** 2 + cos(radians(lat1)) * cos(radians(lat2)) * sin(dlon / 2) ** 2
    return 3958.8 * 2 * asin(min(1.0, sqrt(a)))   # min() guards against rounding above 1

print(round(haversine_miles(40.7128, -74.0060, 42.3601, -71.0589), 1))  # New York to Boston
print(haversine_miles(10, 10, 10, 10))
```

Output:

```text
190.2
0.0
```

## 9. Scoring with a price plus a cost per mile

Combine two measures into one score so a slightly pricier nearby option can beat a cheap far one. *Why it is tricky:* The weight is a judgment call, and you must filter by every hard limit before scoring.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking)

Graph nodes: min/max with key functions

Run it and see:

```python
options = [
    {"name": "far cheap", "price": 10.0, "miles": 12},
    {"name": "near pricey", "price": 11.0, "miles": 1},
]
COST_PER_MILE = 0.25
MAX_MILES = 15

def score(o):
    return o["price"] + COST_PER_MILE * o["miles"]

eligible = [o for o in options if o["miles"] <= MAX_MILES]   # hard limits first
for o in eligible:
    print(o["name"], score(o))
print("best:", min(eligible, key=score)["name"])
```

Output:

```text
far cheap 13.0
near pricey 11.25
best: near pricey
```

## 10. Repeatable sorting

Sort by the score, then by a second key such as the name, so ties always come out in the same order. *Why it is tricky:* Without the second key, equal scores can reorder between runs and make tests flaky.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking), [Bug A: unstable ties](python-day1.html#bug-a-disappearing-order-and-unstable-ties), [Script 4: take the next jobs](python-day1.html#script-4-take-the-next-jobs)

Graph nodes: sorted() vs reversed() vs .sort()

Run it and see:

```python
items = [("pharmacy b", 5.0), ("pharmacy a", 5.0), ("pharmacy c", 4.0)]

# Sort by score, then name, so ties always come out the same way.
print(sorted(items, key=lambda x: (x[1], x[0])))

# Without the second key, ties keep the input order, which may change between runs.
print(sorted(items, key=lambda x: x[1]))
```

Output:

```text
[('pharmacy c', 4.0), ('pharmacy a', 5.0), ('pharmacy b', 5.0)]
[('pharmacy c', 4.0), ('pharmacy b', 5.0), ('pharmacy a', 5.0)]
```

## 11. Lambda with a default argument

Freeze a loop variable by passing it as a default, so the small function sees the value from its own turn. *Why it is tricky:* Without the default, every function sees the last loop value. This is the trickiest single line in the whole app.

Graph nodes: Closures and late binding, lambda: one-expression functions

Run it and see:

```python
late = [lambda: i for i in range(3)]
frozen = [lambda i=i: i for i in range(3)]

print([f() for f in late])    # [2, 2, 2]  every function sees the last i
print([f() for f in frozen])  # [0, 1, 2]  default argument freezes each turn
```

Output:

```text
[2, 2, 2]
[0, 1, 2]
```

## 12. Switching off one limit for one step

Reuse the same ranking code, but pass an unlimited cap for the step where the limit does not apply. *Why it is tricky:* A limit meant for the visit must not silently hide the cheaper drug. Passing the override on purpose beats copying the function.

Graph nodes: Pure functions and side effects, Keyword-only and positional-only parameters

Run it and see:

```python
def rank(options, limit=3):
    ordered = sorted(options, key=lambda o: o["price"])
    return ordered[:limit]

options = [{"n": "x", "price": 9}, {"n": "y", "price": 3}, {"n": "z", "price": 5}, {"n": "w", "price": 1}]
print([o["n"] for o in rank(options)])
# For the step where the cap must not hide anything, reuse the function with no cap.
print([o["n"] for o in rank(options, limit=None)])
```

Output:

```text
['w', 'y', 'z']
['w', 'y', 'z', 'x']
```

## 13. Matching names that differ in case and spacing

Normalize both sides, then compare using sets. *Why it is tricky:* People and AI type names slightly differently, and a miss silently hides valid results.

Practice in Day 1: [Lists, sets and dictionaries](python-day1.html#2-lists-sets-and-dictionaries-express-different-questions), [Q3: dictionary membership](python-day1.html#q3-dictionary-membership)

Graph nodes: set and frozenset, String methods return new strings

Run it and see:

```python
def norm(s):
    return " ".join(s.lower().split())

wanted = {norm(n) for n in ["Amoxicillin  500MG", "ibuprofen"]}
stock = ["amoxicillin 500mg", "IBUPROFEN ", "aspirin"]
print([s for s in stock if norm(s) in wanted])
print("IBUPROFEN " in {"ibuprofen"})  # exact match misses
```

Output:

```text
['amoxicillin 500mg', 'IBUPROFEN ']
False
```

## 14. Filter, then transform

Keep only the items that meet the rules, using a comprehension with a condition. *Why it is tricky:* An empty optional rule means everything passes, which is a special case hidden inside a one-line filter.

Practice in Day 1: [Q5: filter, then transform](python-day1.html#q5-filter-then-transform), [Comprehensions and stable sorting](python-day1.html#3-comprehensions-and-stable-sorting)

Graph nodes: Comprehensions, any() and all() short-circuit

Run it and see:

```python
rows = [{"name": "a", "price": 4}, {"name": "b", "price": 9}, {"name": "c", "price": 2}]

def cheap(rows, max_price=None):
    # An empty optional rule means everything passes.
    return [r["name"].upper() for r in rows if max_price is None or r["price"] <= max_price]

print(cheap(rows, 5))
print(cheap(rows))
print(cheap(rows, 0))   # 0 is a real limit; "if max_price" would get this wrong
```

Output:

```text
['A', 'C']
['A', 'B', 'C']
[]
```

## 15. A regex that refuses a number followed by a unit

Read a price from free text, but use a negative lookahead so under 10 miles is not read as a price. *Why it is tricky:* Lookaheads do not consume text, and a small pattern change can quietly change which numbers match.

Graph nodes: re: regular expressions

Run it and see:

```python
import re

pattern = re.compile(r"\$?(\d+(?:\.\d+)?)(?!\s*(?:miles?|mi)\b)")

print(pattern.findall("Costs $12.50 and 3 miles away"))
print(re.findall(r"\$?(\d+(?:\.\d+)?)", "Costs $12.50 and 3 miles away"))  # no lookahead
```

Output:

```text
['12.50']
['12.50', '3']
```

## 16. Longest name wins

Try the longest candidate names first so a short name cannot cut a longer one off. *Why it is tricky:* The order you try things in is part of the logic, and it is easy to get backwards.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking)

Graph nodes: min/max with key functions, sorted() vs reversed() vs .sort()

Run it and see:

```python
import re

names = ["Metformin", "Metformin XR"]
text = "Do you have metformin xr in stock?"

for name in sorted(names, key=len, reverse=True):   # longest first
    if re.search(re.escape(name), text, re.IGNORECASE):
        print("matched:", name)
        break

for name in names:                                  # wrong order: short name wins
    if name.lower() in text.lower():
        print("wrong order matched:", name)
        break
```

Output:

```text
matched: Metformin XR
wrong order matched: Metformin
```

## 17. Never trust a reply from a model

Strip any code fence, parse the JSON, keep only the allowed fields and run them through the same rules as any other input. Fall back to a default on any problem. *Why it is tricky:* Replies can be wrong in many ways: wrong type, extra chatter, negative numbers. None may reach saved data.

Graph nodes: json: the wire format boundary, dataclasses do not validate; pydantic does, TypedDict for JSON-shaped dicts

Run it and see:

```python
import json, re

ALLOWED = {"name", "max_price"}

def clean_reply(raw):
    raw = re.sub(r"^```(?:json)?\s*|\s*```$", "", raw.strip())   # strip a code fence
    try:
        data = json.loads(raw)
        if not isinstance(data, dict):
            raise ValueError
        out = {k: v for k, v in data.items() if k in ALLOWED}
        if not isinstance(out.get("max_price", 0), (int, float)) or out.get("max_price", 0) < 0:
            raise ValueError
        return out
    except (ValueError, TypeError):
        return {}   # fall back to a default on any problem

print(clean_reply('```json\n{"name": "x", "max_price": 5, "evil": 1}\n```'))
print(clean_reply('{"max_price": -4}'))
print(clean_reply("Sure! Here you go"))
```

Output:

```text
{'name': 'x', 'max_price': 5}
{}
{}
```

## 18. Telling a model which values are allowed

Build the instruction from the real list of options in the data, and ask for JSON only. *Why it is tricky:* The prompt must stay in sync with the data, or the model invents values the code cannot match.

Graph nodes: Enum for closed sets, Literal and Final

Run it and see:

```python
import json

CATEGORIES = ["pharmacy", "clinic", "lab"]   # the real list, from the data

prompt = (
    "Classify the request. Reply with JSON only: "
    + json.dumps({"category": "one of " + ", ".join(CATEGORIES)})
)
print(prompt)
```

Output:

```text
Classify the request. Reply with JSON only: {"category": "one of pharmacy, clinic, lab"}
```

## 19. Small prompts and capped replies

Send only the fields that are needed, ask for a fixed shape, and cut the reply to a maximum length. *Why it is tricky:* This limits what leaves your server and what comes back.

Graph nodes: f-strings, Slicing and shallow copies

Run it and see:

```python
import json

def build_prompt(record):
    needed = {k: record[k] for k in ("name", "zip")}   # send only what is needed
    return "Return JSON {\"ok\": bool}. Data: " + json.dumps(needed)

record = {"name": "Sam", "zip": "02139", "email": "sam@example.com", "notes": "private"}
print(build_prompt(record))

reply = "x" * 1000
print(len(reply[:200]))   # cap the reply length
```

Output:

```text
Return JSON {"ok": bool}. Data: {"name": "Sam", "zip": "02139"}
200
```

## 20. Input rules on the request model

Set bounds on length, price and radius, clean up whitespace before the length checks, and reject infinite or not-a-number values. *Why it is tricky:* The order of checks matters, and not-a-number values can break later steps.

Graph nodes: dataclasses do not validate; pydantic does, Type hints are not enforcement

Run it and see:

```python
import math
from dataclasses import dataclass

@dataclass
class Query:
    text: str
    max_price: float
    radius: float

    def __post_init__(self):
        self.text = " ".join(self.text.split())            # clean whitespace first
        if not 1 <= len(self.text) <= 50:
            raise ValueError("text length")
        for v in (self.max_price, self.radius):
            if math.isnan(v) or math.isinf(v) or v < 0:     # nan compares False to everything
                raise ValueError("bad number")

for args in [("  aspirin  ", 10, 5), ("   ", 10, 5), ("x", float("nan"), 5)]:
    try:
        print(Query(*args))
    except ValueError as exc:
        print("rejected:", exc)
```

Output:

```text
Query(text='aspirin', max_price=10, radius=5)
rejected: text length
rejected: bad number
```

## 21. Skip a bad row, do not stop

Check each data row, log the ones that fail and keep going. *Why it is tricky:* One bad row should not take down the whole list, but skipped rows must still be visible in the logs.

Graph nodes: EAFP vs LBYL, logging, not print, Comprehensions

Run it and see:

```python
import logging
logging.basicConfig(level=logging.WARNING, format="%(levelname)s %(message)s")

rows = [{"name": "a", "price": "4.5"}, {"name": "b", "price": "n/a"}, {"name": "c", "price": "2"}]
good = []
for i, row in enumerate(rows):
    try:
        good.append({"name": row["name"], "price": float(row["price"])})
    except (KeyError, ValueError):
        logging.warning("skipped row %d", i)   # skipped, but visible
print(good)
```

Output:

```text
[{'name': 'a', 'price': 4.5}, {'name': 'c', 'price': 2.0}]
```

## 22. A cache keyed on the file's change time and size

Keep parsed data in memory and reload only when the file's change time or size changes. *Why it is tricky:* Two quick writes can share a timestamp, which is why size is part of the key.

Graph nodes: functools.lru_cache, functools.cached_property, Hashability and the __eq__/__hash__ contract

Run it and see:

```python
import json, os, tempfile

_cache = {"key": None, "data": None}

def load(path):
    st = os.stat(path)
    key = (st.st_mtime_ns, st.st_size)   # size helps when two writes share a timestamp
    if _cache["key"] != key:
        print("reloading")
        _cache["key"], _cache["data"] = key, json.load(open(path))
    return _cache["data"]

with tempfile.NamedTemporaryFile("w", suffix=".json", delete=False) as f:
    json.dump([1, 2], f)
print(load(f.name))
print(load(f.name))   # cached, no reload
with open(f.name, "w") as g:
    json.dump([1, 2, 3], g)
print(load(f.name))
os.remove(f.name)
```

Output:

```text
reloading
[1, 2]
[1, 2]
reloading
[1, 2, 3]
```

## 23. Clean error replies

Replace the default error with one that leaves out the echoed input. *Why it is tricky:* A not-a-number value in the echo cannot be turned into JSON, which would turn a 422 into a 500.

Graph nodes: Custom exceptions, Exception chaining: raise ... from

Run it and see:

```python
import json

def error_body(errors):
    # Drop the echoed input: it may hold values json cannot encode.
    return {"error": "invalid request", "fields": [e["field"] for e in errors]}

errors = [{"field": "price", "input": float("nan")}]
try:
    json.dumps({"detail": errors}, allow_nan=False)
except ValueError as exc:
    print("default reply would break:", exc)
print(json.dumps(error_body(errors)))
```

Output:

```text
default reply would break: Out of range float values are not JSON compliant
{"error": "invalid request", "fields": ["price"]}
```

## 24. A catch-all that records a status

Run the job, record it as completed, skipped or failed, and turn any crash into a failed run. *Why it is tricky:* Skipped (nothing matched) must not look like failed, and a run must never get stuck half done.

Graph nodes: try / except / else / finally, The exception hierarchy

Run it and see:

```python
def run_job(job):
    status = "failed"
    try:
        matched = job()
        status = "completed" if matched else "skipped"   # nothing matched is not a failure
    except Exception:
        status = "failed"                                 # any crash is recorded
    finally:
        print("recorded:", status)                        # never left half done
    return status

run_job(lambda: ["hit"])
run_job(lambda: [])
run_job(lambda: 1 / 0)
```

Output:

```text
recorded: completed
recorded: skipped
recorded: failed
```

## 25. Bounded memory and a short allowed list

Drop the oldest saved items once a cap is reached, and let only the known front end call the API. *Why it is tricky:* Unbounded memory and an open cross-site rule are the two quiet ways a small demo goes wrong.

Practice in Day 1: [Trace C: bounded history](python-day1.html#trace-c-bounded-history), [Script 3: recent unique items](python-day1.html#script-3-recent-unique-items)

Graph nodes: deque: O(1) at both ends, dict: ordered hash table

Run it and see:

```python
from collections import deque

history = deque(maxlen=3)
for q in ["a", "b", "c", "d", "e"]:
    history.append(q)          # oldest is dropped once the cap is hit
print(list(history))

ALLOWED_ORIGINS = {"https://app.example.com"}
for origin in ["https://app.example.com", "https://evil.example.net"]:
    print(origin, origin in ALLOWED_ORIGINS)
```

Output:

```text
['c', 'd', 'e']
https://app.example.com True
https://evil.example.net False
```

## Short videos

- [Await keyword explained (short)](https://www.youtube.com/watch?v=i-dyn6sDFoI) (items 4 and 5)
- [Python AsyncIO Explained in 9 Minutes](https://www.youtube.com/watch?v=q_yk3oV14hE) (item 4)
- [Why a lambda default argument does not update as you expect](https://www.youtube.com/watch?v=fyg9gBGuoKs) (item 11)
- [Closures in Python, explained with animations](https://www.youtube.com/watch?v=tNSOaA1z6Uo) (item 11)
- [Python comprehensions: how they work and why to use them](https://www.youtube.com/watch?v=3dt4OGnU5sM) (items 3, 14 and 21)

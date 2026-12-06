# Tricky Python patterns: 25 ideas from a small API

The 25 trickiest Python ideas from a small price-comparison API with an optional AI step, written as general patterns. It connects each idea to the matching Python Day 1 sections and the Python fundamentals nodes in the graph. Nothing here is specific to one codebase.

Python Day 1 is [here](python-day1.html). Node names below match the Python fundamentals nodes in the graph.

## 1. Try several fallbacks in order

Loop over a list of options, try each one, and move to the next when a call fails. *Why it is tricky:* You must treat a broken credential differently from a flaky service, and still return something sensible when every option fails.

Graph nodes: try / except / else / finally, Retries with backoff and idempotency

## 2. Allow-lists instead of trust

Only accept values that pass a fixed rule, such as a required name suffix, even for values set by an override. *Why it is tricky:* A safety rule that lives in one place is hard to bypass. The same rule copied across the code is easy to forget.

Graph nodes: Enum for closed sets, assert: invariants, not validation

## 3. Config list with a built-in backup, de-duplicated in order

Read a saved list when it exists, otherwise use a built-in default, then remove duplicates while keeping the order. *Why it is tricky:* A missing or broken file has to be ignored on purpose, and plain set() would lose the order.

Practice in Day 1: [Script 3: recent unique items](python-day1.html#script-3-recent-unique-items)

Graph nodes: dict: ordered hash table, EAFP vs LBYL

## 4. A time budget for a whole sequence of calls

Give the whole walk one overall limit, not only a limit per call. *Why it is tricky:* A limit per call can add up to a very long wait. You also have to decide what happens to work cancelled halfway.

Graph nodes: Timeouts and cancellation, asyncio: one thread, one loop

## 5. A step that never raises

Return a result plus a reason instead of raising, so the caller can always fall back to a plain default. *Why it is tricky:* Every caller depends on the two-part return shape, and the reason text often reaches the user.

Graph nodes: The exception hierarchy, None and sentinels

## 6. Sorting errors into kinds

Treat a rejected credential, a rate limit, a server error, a network error and an empty reply as different cases. *Why it is tricky:* Retrying the wrong kind wastes time. Giving up on the wrong kind throws away a good option.

Graph nodes: TypeError vs ValueError (and friends), The exception hierarchy

## 7. Keeping secrets out of logs and responses

Read a secret from the environment only, and log only the kind of failure. *Why it is tricky:* Code that builds messages and writes logs is exactly where a secret leaks by accident.

Graph nodes: Configuration through os.environ, logging, not print

## 8. Distance between two coordinates

Compute great-circle distance with the haversine formula. *Why it is tricky:* The math is dense, and a clamp is needed so rounding error cannot break the inverse sine.

Graph nodes: Numbers: int, float, Decimal, Operators: /, //, %, **

## 9. Scoring with a price plus a cost per mile

Combine two measures into one score so a slightly pricier nearby option can beat a cheap far one. *Why it is tricky:* The weight is a judgment call, and you must filter by every hard limit before scoring.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking)

Graph nodes: min/max with key functions

## 10. Repeatable sorting

Sort by the score, then by a second key such as the name, so ties always come out in the same order. *Why it is tricky:* Without the second key, equal scores can reorder between runs and make tests flaky.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking), [Bug A: unstable ties](python-day1.html#bug-a-disappearing-order-and-unstable-ties), [Script 4: take the next jobs](python-day1.html#script-4-take-the-next-jobs)

Graph nodes: sorted() vs reversed() vs .sort()

## 11. Lambda with a default argument

Freeze a loop variable by passing it as a default, so the small function sees the value from its own turn. *Why it is tricky:* Without the default, every function sees the last loop value. This is the trickiest single line in the whole app.

Graph nodes: Closures and late binding, lambda: one-expression functions

## 12. Switching off one limit for one step

Reuse the same ranking code, but pass an unlimited cap for the step where the limit does not apply. *Why it is tricky:* A limit meant for the visit must not silently hide the cheaper drug. Passing the override on purpose beats copying the function.

Graph nodes: Pure functions and side effects, Keyword-only and positional-only parameters

## 13. Matching names that differ in case and spacing

Normalize both sides, then compare using sets. *Why it is tricky:* People and AI type names slightly differently, and a miss silently hides valid results.

Practice in Day 1: [Lists, sets and dictionaries](python-day1.html#2-lists-sets-and-dictionaries-express-different-questions), [Q3: dictionary membership](python-day1.html#q3-dictionary-membership)

Graph nodes: set and frozenset, String methods return new strings

## 14. Filter, then transform

Keep only the items that meet the rules, using a comprehension with a condition. *Why it is tricky:* An empty optional rule means everything passes, which is a special case hidden inside a one-line filter.

Practice in Day 1: [Q5: filter, then transform](python-day1.html#q5-filter-then-transform), [Comprehensions and stable sorting](python-day1.html#3-comprehensions-and-stable-sorting)

Graph nodes: Comprehensions, any() and all() short-circuit

## 15. A regex that refuses a number followed by a unit

Read a price from free text, but use a negative lookahead so under 10 miles is not read as a price. *Why it is tricky:* Lookaheads do not consume text, and a small pattern change can quietly change which numbers match.

Graph nodes: re: regular expressions

## 16. Longest name wins

Try the longest candidate names first so a short name cannot cut a longer one off. *Why it is tricky:* The order you try things in is part of the logic, and it is easy to get backwards.

Practice in Day 1: [Q10: deterministic tie-breaking](python-day1.html#q10-deterministic-tie-breaking)

Graph nodes: min/max with key functions, sorted() vs reversed() vs .sort()

## 17. Never trust a reply from a model

Strip any code fence, parse the JSON, keep only the allowed fields and run them through the same rules as any other input. Fall back to a default on any problem. *Why it is tricky:* Replies can be wrong in many ways: wrong type, extra chatter, negative numbers. None may reach saved data.

Graph nodes: json: the wire format boundary, dataclasses do not validate; pydantic does, TypedDict for JSON-shaped dicts

## 18. Telling a model which values are allowed

Build the instruction from the real list of options in the data, and ask for JSON only. *Why it is tricky:* The prompt must stay in sync with the data, or the model invents values the code cannot match.

Graph nodes: Enum for closed sets, Literal and Final

## 19. Small prompts and capped replies

Send only the fields that are needed, ask for a fixed shape, and cut the reply to a maximum length. *Why it is tricky:* This limits what leaves your server and what comes back.

Graph nodes: f-strings, Slicing and shallow copies

## 20. Input rules on the request model

Set bounds on length, price and radius, clean up whitespace before the length checks, and reject infinite or not-a-number values. *Why it is tricky:* The order of checks matters, and not-a-number values can break later steps.

Graph nodes: dataclasses do not validate; pydantic does, Type hints are not enforcement

## 21. Skip a bad row, do not stop

Check each data row, log the ones that fail and keep going. *Why it is tricky:* One bad row should not take down the whole list, but skipped rows must still be visible in the logs.

Graph nodes: EAFP vs LBYL, logging, not print, Comprehensions

## 22. A cache keyed on the file's change time and size

Keep parsed data in memory and reload only when the file's change time or size changes. *Why it is tricky:* Two quick writes can share a timestamp, which is why size is part of the key.

Graph nodes: functools.lru_cache, functools.cached_property, Hashability and the __eq__/__hash__ contract

## 23. Clean error replies

Replace the default error with one that leaves out the echoed input. *Why it is tricky:* A not-a-number value in the echo cannot be turned into JSON, which would turn a 422 into a 500.

Graph nodes: Custom exceptions, Exception chaining: raise ... from

## 24. A catch-all that records a status

Run the job, record it as completed, skipped or failed, and turn any crash into a failed run. *Why it is tricky:* Skipped (nothing matched) must not look like failed, and a run must never get stuck half done.

Graph nodes: try / except / else / finally, The exception hierarchy

## 25. Bounded memory and a short allowed list

Drop the oldest saved items once a cap is reached, and let only the known front end call the API. *Why it is tricky:* Unbounded memory and an open cross-site rule are the two quiet ways a small demo goes wrong.

Practice in Day 1: [Trace C: bounded history](python-day1.html#trace-c-bounded-history), [Script 3: recent unique items](python-day1.html#script-3-recent-unique-items)

Graph nodes: deque: O(1) at both ends, dict: ordered hash table

## Short videos

- [Await keyword explained (short)](https://www.youtube.com/watch?v=i-dyn6sDFoI) (items 4 and 5)
- [Python AsyncIO Explained in 9 Minutes](https://www.youtube.com/watch?v=q_yk3oV14hE) (item 4)
- [Why a lambda default argument does not update as you expect](https://www.youtube.com/watch?v=fyg9gBGuoKs) (item 11)
- [Closures in Python, explained with animations](https://www.youtube.com/watch?v=tNSOaA1z6Uo) (item 11)
- [Python comprehensions: how they work and why to use them](https://www.youtube.com/watch?v=3dt4OGnU5sM) (items 3, 14 and 21)

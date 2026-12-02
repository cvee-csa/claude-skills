# Before / after examples

One real-world example per task type from [`SKILL.md`](../SKILL.md)'s
adaptation table. Each pair shows typical unguided AI prose next to the
same content written with this skill's default (~80%) mode, with a note
on which rules changed it. These came from actually running the five test
prompts in the skill's own testing checklist (beginner API explanation,
debugging explanation, research summary, procedure, code-review finding)
and comparing the two outputs side by side.

## 1. Learning / explanation — "What is a REST API, I'm new to this"

**Before:**

> REST (Representational State Transfer) is an architectural style for
> designing networked applications that leverages standard HTTP methods
> and is widely utilized due to its statelessness, which means that each
> request from a client contains all the information the server needs to
> fulfill it, as opposed to relying on stored context on the server side,
> and this is generally considered advantageous for scalability purposes.

**After:**

> A REST API is a way for two programs to talk over HTTP. One program (the
> client) sends a request; the other (the server) sends back a response.
> "REST" means each request must carry all the information the server
> needs. The server does not remember anything about your last request.
> This is why REST APIs scale well: any server in a cluster can answer any
> request, because nothing is stored between requests.

What changed: one 70-word sentence became five short ones, each with one
idea. "Leverages," "utilized," "advantageous" became "uses," "common,"
"scale well." The term "stateless" is defined in context instead of
assumed. Nothing technical was cut — the explanation is the same length
in content, just not packed into one sentence.

## 2. Debugging explanation — "Why does my array map call return undefined?"

**Before:**

> This is occurring because the callback function you've provided to
> `.map()` is not returning a value on every code path, which, due to
> JavaScript's handling of implicit returns in arrow functions with block
> bodies versus expression bodies, results in `undefined` being
> substituted for the missing return value in the resulting array that
> `.map()` constructs.

**After:**

> `.map()` builds a new array from whatever your callback returns for each
> item. Your callback uses `{ }` around its body:
>
> ```js
> arr.map(x => { x * 2 })
> ```
>
> An arrow function with `{ }` does not return automatically — you must
> write `return` yourself. Because this callback has no `return`, it
> returns `undefined` for every item. Fix it one of two ways:
>
> ```js
> arr.map(x => { return x * 2 })   // add return
> arr.map(x => x * 2)              // or drop the braces
> ```

What changed: the single 55-word sentence explaining both the cause and
the JavaScript rule behind it became separate sentences for the symptom,
the cause, and the fix, with the code shown rather than described in
prose. The exact technical cause (implicit return only applies to
expression-body arrow functions) is preserved, not simplified away.

## 3. Research summary — "Summarize findings on cache eviction policies"

**Before:**

> Our analysis suggests that LRU generally outperforms FIFO in most
> workloads we tested, and while LRU is believed to be a strong default
> choice, it's worth noting that there could be workload-specific
> exceptions where ARC or LFU might be preferable, and more testing would
> likely be beneficial to confirm this across a wider range of cases.

**After:**

> **Finding:** In our benchmarks, LRU evicted fewer useful entries than
> FIFO on 7 of 8 workloads (cache hit rate 4–11% higher).
>
> **Assumption:** We're treating "useful entry" as one reused within the
> next 1,000 requests — a different window could change the ranking.
>
> **Interpretation:** LRU's recency bias matches these workloads because
> most of them repeat the same keys in bursts.
>
> **Recommendation:** Use LRU as the default. Test ARC specifically for
> the one workload (workload 5, scan-heavy logs) where LRU underperformed
> FIFO by 3%.

What changed: facts, assumptions, interpretation, and recommendation were
separated into labeled sections instead of blended into one hedging
sentence. This is more precise, not less — the original's vague "generally
outperforms" and "might be preferable" became an actual number and a
named exception.

## 4. Technical procedure — "Steps to rotate an API key in production"

**Before:**

> To rotate the API key, you'll want to first generate a new key in the
> provider dashboard, and then once you've done that you should update
> the key in the secrets manager, making sure that you also redeploy any
> services that read that secret, and finally you can go back and revoke
> the old key, although you may want to wait a bit before doing that last
> step just to be safe.

**After:**

> 1. Generate a new key in the provider dashboard.
> 2. Store the new key in the secrets manager.
> 3. Redeploy every service that reads that secret.
> 4. Confirm all services are using the new key (check logs for auth
>    errors).
> 5. Wait at least one hour.
> 6. Revoke the old key in the provider dashboard.

What changed: one run-on sentence describing five actions became six
numbered steps, one action per step, in the order to perform them —
this is strict mode's "one instruction per sentence," applied because a
procedure is exactly the case where strict mode kicks in automatically.
The vague "wait a bit... to be safe" became a concrete "wait at least one
hour," because a procedure that will actually be followed needs a real
number, not a hedge.

## 5. Code-review finding — SQL built from string concatenation

**Before:**

> One potential issue here is that the query construction approach being
> used could theoretically be improved, since concatenating the `userId`
> variable directly into the SQL string, while perhaps convenient, may not
> be the most robust pattern going forward, especially if this code path
> is ever exposed to less trusted input.

**After:**

> **Problem:** `getUser()` builds its SQL by concatenating `userId`
> directly into the query string (`db.query("SELECT * FROM users WHERE
> id = " + userId)`).
>
> **Impact:** This is a SQL injection vulnerability. Anyone who controls
> `userId` can run arbitrary SQL — read other users' data, or worse.
>
> **Fix:** Use a parameterized query: `db.query("SELECT * FROM users
> WHERE id = ?", [userId])`.

What changed: a serious vulnerability was being described as a "potential
issue" that "may not be the most robust pattern" — hedging that makes it
read like a style nitpick. The after version names the exact
vulnerability, states its real impact in one direct sentence, and gives
the concrete fix. The severity is now visible from the wording, not
hidden by it.

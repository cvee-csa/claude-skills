---
name: "zendesk-task-tracker"
description: "Track Cath's personal tasks as Zendesk tickets — creating a ticket starts a task, solving it marks completion. Use when she asks to make/open a new ticket or task (often 'Title: ... / Estimated Minutes: ...'), or to solve/close/complete/mark done one of her personal task tickets (tagged personal_task). Not for requester tickets she is working — those belong to zendesk-ticket-followup-direct (or the review tool's zendesk-ticket-followup)."
---

# Zendesk Personal Task Tracker

Personal task tickets for Catherine Vee at Cloud Security Alliance. Creating a ticket = starting a task. Solving a ticket = finishing it.

## Fixed values (verified against live Zendesk 2026-12-02)

| What | Value |
|---|---|
| Zendesk instance | `cloudsecurityalliance.zendesk.com` |
| Requester and assignee | Catherine Vee, user `38942574549655` |
| Group | IT-Operations, `7783360594455` (her default group; every past personal task uses it) |
| Tag | `personal_task` |
| Type / priority | `task` / `low` |
| Department — field `8510083340695` (tagger) | `"it"` |
| Estimated minutes spent resolving — field `29450755118359` (integer) | per ticket |
| Ticket Allocation — field `42288679067287` (tagger) | `"csa"` |

Department and Ticket Allocation never change. Only estimated minutes varies. All three custom fields are required by Zendesk when solving; omitting one causes an API error. If Zendesk rejects one of these values, re-check it at `/api/v2/ticket_fields/{id}.json` instead of guessing.

---

## Authentication

Two routes, in this order. Do not use a Zendesk connector.

### Route 1 — Zendesk OAuth, client credentials (first choice)

Runs in `device_bash` on Cath's computer. OAuth scope for this skill: `tickets:read tickets:write`.

- **Credentials:** Cath's folder `~/.config/zendesk-oauth/` holds `client.json` (`subdomain`, `client_id`, `client_secret`), which she created herself. The helper finds it under `$HOME/mnt/*/client.json`. If no connected folder holds it, request access to `~/.config/zendesk-oauth` once with `device_request_folder_access`; if that is declined, or `device_bash` is not available in this session, use route 2.
- **Never** print, `cat`, copy, log or commit `client.json` or any `token-*.json` file, and never put their contents in chat or in the claude-skills repo.
- **Helper:** if `$HOME/zd.py` does not exist in this session yet, create it with exactly this content (`cat > "$HOME/zd.py" <<'PY'` … `PY`). It swaps the client ID and secret for an access token, caches the token (mode 600) beside `client.json` for up to 24 hours, retries once with a fresh token on a 401, and prints only the API response.
  ```python
  import glob, hashlib, json, os, sys, time, urllib.error, urllib.request
  # Zendesk OAuth (client credentials) helper. Never prints the client secret or tokens.
  SCOPE = os.environ.get("ZD_SCOPE") or sys.exit("set ZD_SCOPE")
  DIRS = [d for d in glob.glob(os.path.expanduser("~/mnt/*")) if os.path.isfile(d + "/client.json")]
  if not DIRS: sys.exit("NO_CLIENT_FILE: no connected folder holds client.json")
  D = DIRS[0]
  C = json.load(open(D + "/client.json"))
  BASE = "https://%s.zendesk.com" % C["subdomain"]
  TOK = "%s/token-%s.json" % (D, hashlib.sha1(SCOPE.encode()).hexdigest()[:8])

  def _http(method, path, body=None, bearer=None):
      h = {"Content-Type": "application/json"}
      if bearer: h["Authorization"] = "Bearer " + bearer
      data = json.dumps(body).encode() if body is not None else None
      rq = urllib.request.Request(BASE + path, data=data, headers=h, method=method)
      try:
          with urllib.request.urlopen(rq, timeout=30) as r:
              raw = r.read()
              return r.status, (json.loads(raw) if raw else {})
      except urllib.error.HTTPError as e:
          return e.code, {"error_body": e.read()[:400].decode(errors="replace")}

  def _token(force=False):
      if not force:
          try:
              t = json.load(open(TOK))
              if t["exp"] > time.time() + 120: return t["access_token"]
          except Exception: pass
      st, r = _http("POST", "/oauth/tokens", {"grant_type": "client_credentials", "client_id": C["client_id"],
                                              "client_secret": C["client_secret"], "scope": SCOPE})
      if st != 200 or "access_token" not in r: sys.exit("OAUTH_FAILED: HTTP %s %s" % (st, r.get("error_body", "")[:200]))
      t = {"access_token": r["access_token"], "exp": time.time() + min(int(r.get("expires_in") or 86400), 86400)}
      fd = os.open(TOK, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
      os.write(fd, json.dumps(t).encode()); os.close(fd)
      return t["access_token"]

  def call(method, path, body=None):
      st, r = _http(method, path, body, _token())
      if st == 401: st, r = _http(method, path, body, _token(force=True))
      if st >= 400: sys.exit("HTTP %s %s %s: %s" % (st, method, path, r.get("error_body", "")[:300]))
      return r

  if __name__ == "__main__":
      m, p = sys.argv[1], sys.argv[2]
      b = json.loads(sys.argv[3]) if len(sys.argv) > 3 else None
      print(json.dumps(call(m, p, b)))
  ```
- **Calling it:** `ZD_SCOPE="tickets:read tickets:write" python3 "$HOME/zd.py" METHOD PATH ['JSON_BODY']`. Build JSON bodies with `jq -nc --arg ...` so titles with quotes stay valid, and pipe responses through `jq` to keep only what is needed (id, subject, status, error).
- **Errors:** `NO_CLIENT_FILE` → folder not connected (see above). `OAUTH_FAILED: HTTP 401 invalid_client` → the client ID or secret in `client.json` is wrong, or the OAuth client was deleted; tell Cath and use route 2. A 403 on a call → the OAuth client lacks a scope this call needs; tell Cath which.

### Route 2 — web browser (fallback)

Cath's signed-in Zendesk session in Chrome. Needs Claude in Chrome connected and Cath signed in to Zendesk. Use the REST API from a Zendesk tab; click through the web UI only if the API calls fail (see "Handling failures").

Open a new tab on `https://cloudsecurityalliance.zendesk.com/api/v2/users/me.json` (same origin is required). Writes need the session's CSRF token, which `users/me` returns. Define the helper at the top of every `javascript_tool` call, and never print the token:

```js
const t=(await fetch('/api/v2/users/me.json').then(r=>r.json())).user.authenticity_token;
const zd=(method,path,body)=>fetch(path,{method,headers:{'Content-Type':'application/json','X-CSRF-Token':t},body:body&&JSON.stringify(body)}).then(async r=>({status:r.status,json:await r.json().catch(()=>null)}));
```

Return only what is needed (status, ticket id, error text), not whole JSON responses. Close the tab when finished.

---

## Creating a task ticket

Cath will typically say something like:
> "Make a new ticket: Title: [ISP] Fix the router / Estimated Minutes: 15"

### What to ask if not provided
- **Title** (required) — often has a category prefix like `[ISP]`, `[Reporting]`.
- **Estimated minutes** (required) — integer.

### Steps (all three happen automatically every time — no need to ask)

1. **Create the ticket.** The first comment is the title, as the requester's description. The ticket body is the same on both routes:
   ```json
   {"ticket":{"subject":TITLE,"comment":{"body":TITLE},"type":"task","priority":"low","tags":["personal_task"],
     "requester_id":38942574549655,"assignee_id":38942574549655,"group_id":7783360594455,
     "custom_fields":[{"id":8510083340695,"value":"it"},{"id":29450755118359,"value":EST_MINS},{"id":42288679067287,"value":"csa"}]}}
   ```
   - Route 1:
     ```bash
     body=$(jq -nc --arg s "$TITLE" --argjson m "$EST_MINS" '{ticket:{subject:$s,comment:{body:$s},type:"task",priority:"low",tags:["personal_task"],requester_id:38942574549655,assignee_id:38942574549655,group_id:7783360594455,custom_fields:[{id:8510083340695,value:"it"},{id:29450755118359,value:$m},{id:42288679067287,value:"csa"}]}}')
     ZD_SCOPE="tickets:read tickets:write" python3 "$HOME/zd.py" POST /api/v2/tickets.json "$body" | jq '{id:.ticket.id,subject:.ticket.subject}'
     ```
   - Route 2: `await zd('POST','/api/v2/tickets.json',BODY)` with the same body.
2. **Internal note:** `PUT /api/v2/tickets/{id}.json` with `{"ticket":{"comment":{"body":"Ticket has been received","public":false}}}`
3. **Public reply:** `PUT /api/v2/tickets/{id}.json` with `{"ticket":{"comment":{"body":"Ticket has been received for processing.","public":true}}}`

Send steps 2 and 3 as separate calls so they post in that order. The public reply is always posted, even though Cath is the requester; do not skip it.

Confirm with: `Created #<id> — <title> (<N> min)`.

---

## Solving a ticket

Cath will say "solve" (or "close", "done", "mark as complete").

1. **Pick the ticket.** Use the ID she gives; otherwise the most recently created ticket in this conversation. If neither is clear, ask: "Solve ticket #XXXXXX ([title])?"
2. **Read it first:** `GET /api/v2/tickets/{id}.json` (route 1: pipe through `jq '.ticket | {subject,tags,status,mins:(.custom_fields[]|select(.id==29450755118359)|.value)}'`).
   - **Guard:** if its tags do not include `personal_task`, stop and ask: "#X isn't a personal task ticket — solve it with the IT/CSA task fields anyway?"
   - **Minutes:** take the current value of field `29450755118359` from the ticket. Do not rely on conversation memory; the ticket may have been made in an earlier session. If Cath gives an actual time when solving ("solve, took 25"), use that instead. If the field is empty and she gave no time, ask.
3. **Solve:** `PUT /api/v2/tickets/{id}.json` with status `solved` and all three custom fields:
   ```json
   {"ticket":{"status":"solved","custom_fields":[{"id":8510083340695,"value":"it"},{"id":29450755118359,"value":MINS},{"id":42288679067287,"value":"csa"}]}}
   ```
4. Confirm with: `Solved #<id> — <title> (<N> min)`.

---

## Handling failures

- **Route 1 fails** (see its errors above): say why in one line, then use route 2 for the rest of the task.
- **Route 2 — 401/403 or a sign-in page:** ask Cath to sign in to Zendesk in Chrome, then retry once.
- **Validation error (422)** on either route — read the error text; it usually names the field. Re-check the value against the fixed-values table and `/api/v2/ticket_fields/{id}.json`.
- **Web UI fallback** (route 2, only if the REST calls fail):
  1. Navigate to `https://cloudsecurityalliance.zendesk.com/agent`
  2. Click **+ Add → Ticket**
  3. Fill in: Subject, Type = Task, Priority = Low, Assignee = IT-Operations / Catherine Vee ("Take it" sets the IT-Operations group)
  4. Tag: `personal_task`
  5. Custom fields: Department = IT, Estimated minutes = `<est_mins>`, Ticket Allocation = CSA
  6. Submit, then add the internal note and the public reply in the ticket's comment box.

---

## One-time setup (Cath does this; Claude never handles the secret)

1. Zendesk Admin Center → Apps and integrations → APIs → Zendesk API → OAuth Clients → Add OAuth client. Client kind: Confidential. No redirect URL is needed. Copy the secret when it is shown (it is shown once).
2. In Terminal on the Mac:
   ```zsh
   mkdir -p ~/.config/zendesk-oauth && chmod 700 ~/.config/zendesk-oauth
   read -r "id?Client identifier: "; read -rs "sec?Client secret: "; echo
   (umask 077; printf '{"subdomain":"cloudsecurityalliance","client_id":"%s","client_secret":"%s"}\n' "$id" "$sec" > ~/.config/zendesk-oauth/client.json); unset sec
   ```
3. Connect `~/.config/zendesk-oauth` to a session (Add folder) when doing Zendesk work, or approve Claude's folder-access request.

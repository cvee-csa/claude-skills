---
name: "zendesk-ticket-followup-direct"
description: "Work a CSA Zendesk ticket's back-and-forth for Cath by reading Zendesk directly (Zendesk OAuth first, then her signed-in Chrome session): read new comments, verify answers in live systems, do approved work, and draft a concise reply for her to send. Use when Cath shares a cloudsecurityalliance.zendesk.com ticket link or a ticket number (e.g. #164473), or says a requester replied, updated, or asked something on a ticket she is working. Differs from the review tool's zendesk-ticket-followup, which works from the tool's cleaned thread. Not for her personal task tickets (zendesk-task-tracker)."
---

# Zendesk ticket follow-up loop (direct Zendesk access)

Use when Cath shares a CSA Zendesk ticket (cloudsecurityalliance.zendesk.com) or says a new reply/update/question came in on a ticket she is working.

Goal: every requester question gets an accurate, verified, concise answer, and nothing is changed or posted without Cath's OK.

## Authentication

This skill only reads from Zendesk; it never posts. Two routes, in this order. Do not use a Zendesk connector.

### Route 1 — Zendesk OAuth, client credentials (first choice)

Runs in `device_bash` on Cath's computer. OAuth scope for this skill: `tickets:read users:read` (read only).

- **Credentials:** Cath's folder `~/.config/zendesk-oauth/` holds `client.json` (`subdomain`, `client_id`, `client_secret`), which she created herself. The helper finds it under `$HOME/mnt/*/client.json`. If no connected folder holds it, request access to `~/.config/zendesk-oauth` once with `device_request_folder_access`; if that is declined, or `device_bash` is not available in this session, use route 2.
- **Never** print, `cat`, copy, log or commit `client.json` or any `token-*.json` file, and never put their contents in chat or in the claude-skills repo.
- **Helper:** if `$HOME/zd.py` does not exist in this session yet, create it with exactly this content (`cat > "$HOME/zd.py" <<'PY'` … `PY`). It swaps the client ID and secret for an access token, caches the token (mode 600) beside `client.json` for up to 24 hours, retries once with a fresh token on a 401, and prints only the API response. (zendesk-task-tracker uses the same helper.)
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
- **Errors:** `NO_CLIENT_FILE` → folder not connected (see above). `OAUTH_FAILED: HTTP 401 invalid_client` → the client ID or secret in `client.json` is wrong, or the OAuth client was deleted; tell Cath and use route 2. A 403 → the OAuth client lacks a scope this read needs; tell Cath which.

### Route 2 — web browser (fallback)

Cath's signed-in Zendesk session in Chrome. Needs Claude in Chrome connected and Cath signed in to Zendesk; if a call returns 401/403 or a sign-in page, ask her to sign in, then retry once. Work in a new tab on the Zendesk instance (same origin is required) and close it when finished.

## 1. Read only what's new
- Get the ticket header and the newest comments, newest first, reading back to Cath's last public reply so nothing in between is missed. Both routes print the same summary: for each comment, time, author name and role (requester / CC / agent / Cath), public or internal, attachments, and plain-text body (links replaced with `[link]`, which keeps output from being blocked).
  - Route 1 (replace `TICKET_ID`):
    ```bash
    ZD_SCOPE="tickets:read users:read" python3 - TICKET_ID <<'PY'
    import os, re, sys; sys.path.insert(0, os.path.expanduser("~")); from zd import call
    ID, CATH = sys.argv[1], 38942574549655
    t = call("GET", f"/api/v2/tickets/{ID}.json")["ticket"]
    j = call("GET", f"/api/v2/tickets/{ID}/comments.json?sort_order=desc&per_page=10&include=users")
    who = {u["id"]: u["name"] + " (" + ("requester" if u["id"] == t["requester_id"] else u["role"]) + ")" for u in j.get("users", [])}
    out, reached = [], False
    for c in j["comments"]:
        att = ", ".join(a["file_name"] + " [" + a["content_type"] + "]" for a in c["attachments"])
        out.append(f"{c['created_at']} | {who.get(c['author_id'], c['author_id'])} | public:{c['public']}"
                   + (f" | attachments: {att}" if att else "") + "\n" + re.sub(r"https?://\S+", "[link]", c["plain_body"])[:1500])
        if c["public"] and c["author_id"] == CATH: reached = True; break
    print(f"#{ID} {t['subject']} | status:{t['status']} | CCs:{len(t['collaborator_ids'])}\n" + "\n-----\n".join(out)
          + ("\n[more: Cath has no public reply in the last 10 comments — read further back]" if not reached and j.get("next_page") else ""))
    PY
    ```
  - Route 2: extract with javascript_tool rather than reading raw JSON (html_body is huge):
    ```js
    const ID=TICKET_ID, CATH=38942574549655;
    const t=(await fetch(`/api/v2/tickets/${ID}.json`).then(r=>r.json())).ticket;
    const j=await fetch(`/api/v2/tickets/${ID}/comments.json?sort_order=desc&per_page=10&include=users`).then(r=>r.json());
    const who=Object.fromEntries((j.users||[]).map(u=>[u.id,u.name+' ('+(u.id===t.requester_id?'requester':u.role)+')']));
    const out=[]; let reached=false;
    for(const c of j.comments){
      out.push(c.created_at+' | '+(who[c.author_id]||c.author_id)+' | public:'+c.public
        +(c.attachments.length?' | attachments: '+c.attachments.map(a=>a.file_name+' ['+a.content_type+']').join(', '):'')
        +'\n'+c.plain_body.replace(/https?:\/\/\S+/g,'[link]').slice(0,1500));
      if(c.public&&c.author_id===CATH){reached=true;break;}
    }
    `#${ID} ${t.subject} | status:${t.status} | CCs:${t.collaborator_ids.length}\n`+out.join('\n-----\n')
      +(!reached&&j.next_page?'\n[more: Cath has no public reply in the last 10 comments — read further back]':'')
    ```
- If the newest comment is Cath's own public reply, nothing new has come in; say so and stop.
- On the first visit, or when the output says `[more: ...]`, read the full thread once (follow `next_page`), including the original request's requirements list.
- Note who wrote each new comment (requester vs. CC vs. agent vs. Cath) and whether it is internal (public:false).
- **Attachments:** when a new comment has an image or document attached (screenshot, error, export), open it in the ticket's agent view in Chrome (`/agent/tickets/{id}`) and look at it before answering. If Chrome is unavailable, say which attachments went unread. A screenshot is often the actual question.
- List every question or request in the new comments, plus any earlier ones still unanswered.

## 2. Verify before answering
- Never answer from memory or assumption. Check the live system: Airtable (data, interface, sharing panel), Google Admin / audit logs, GitHub, etc., via the browser or connectors.
- When the question is "what does X see", check from X's perspective (e.g. Airtable interface "Previewing as" a judge, a user list's permission levels). Turn preview mode off afterwards.
- Check permissions by actual role (Owner / Creator / Editor / guest), not by assumption.
- If a check can't be done, say so plainly instead of guessing.

## 3. Do the work, within limits
- Read-only checks: go ahead.
- Changes that are clearly within what Cath already approved: go ahead, then report.
- Anything else (sharing/invites, deleting records, new records, settings, emails): ask Cath first.
- Security or admin settings (Google Admin, Airtable Enterprise admin, sharing restrictions): never change them; explain options and let Cath act.
- Never click Delete, Send, Invite or Publish without that specific approval. Prefer unambiguous menus (e.g. a record's "..." menu → Delete) over ambiguous buttons.
- After any bulk change, verify counts (total records, per-group counts, no duplicates).

## 4. Draft the reply
- Use the message compose card (kind "other") when it is available; otherwise put the draft in a plain code block so it copies cleanly. Sign it "Catherine".
- Follow Cath's writing-style skills when they are loaded (e.g. passive-voice-writing, which covers ticket responses).
- Answer every open question, numbered in the order asked. Nothing beyond what was asked.
- Short: one or two lines per answer. Include links the requester needs.
- Flag anything unconfirmed as a question rather than stating it (e.g. "Confirm the deadline is Oct 22?").
- Mention anything the requester should know that changes their next step (e.g. invites already went out).
- Never post to Zendesk. Cath reviews and sends.

## 5. Report to Cath
After the draft, give a few short bullets only:
- What was verified or changed.
- Anything in the draft to double-check before sending.
- Suggested status when sending: **Pending** (waiting on the requester), **On-hold** (waiting on a third party or internal work), or **Solved** (nothing left open).
- Loose ends to track (cleanup of test data, access removal dates, pending acceptances). Offer to set a reminder for dated follow-ups.

## Style
- Concise. No recap of earlier steps.
- Own mistakes plainly and correct them.
- Keep supporting files (instructions, scripts) accurate; re-check them against the live system when asked.

## One-time setup (Cath does this; Claude never handles the secret)
See zendesk-task-tracker: create a confidential OAuth client in Admin Center (no redirect URL needed), write `~/.config/zendesk-oauth/client.json` yourself in Terminal (mode 600), and connect that folder when doing Zendesk work. One client can serve both skills; each skill requests only the scopes it needs.

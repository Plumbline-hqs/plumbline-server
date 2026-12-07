# Opting out

Plumbline scans public Stellar anchors so wallets and users can see whether an
anchor conforms to the SEPs it claims to implement. Being listed is not
something an anchor has to accept. Ask to be removed and you are removed — no
argument, and no requirement to explain why.

## What Plumbline sends your anchor

- Only `GET`, `HEAD` and `OPTIONS`. Plumbline never sends a `POST` to an anchor.
- One request in flight per host, at least two seconds apart, with jitter, so
  scans never arrive as a burst.
- A `User-Agent` naming this project and carrying a contact address, so any log
  entry is traceable to a person:
  `plumbline-checks (+https://github.com/Plumbline-hqs/plumbline-checks; vjfamzy@gmail.com)`.
- No authentication, no signing, no deposit or withdrawal flow. SEP-10
  challenges are fetched and verified client-side; they are never signed and
  never submitted to a token endpoint, and no account is ever funded.
- Results are stored and published: per-check status, the message, the spec
  clause, and a truncated, redacted response body as evidence.

## How to opt out

Either channel is enough; use whichever suits you.

**Email** — write to **vjfamzy@gmail.com** with the home domain in the subject
line. This is the address carried in the `User-Agent` Plumbline sends, so it is
also the right place to reply to a scan you did not expect, or to ask what a
result means before deciding anything. No reason needed.

**GitHub issue** — open an issue in this repository and say which home domain
to remove:

<https://github.com/Plumbline-hqs/plumbline-server/issues/new?labels=opt-out&title=Opt+out:+example.com>

The issue tracker needs nothing beyond a GitHub account, and keeps the request
on the public record.

If you would rather send the change yourself, open a pull request adding an
entry to `seeds/optout.yaml`:

```yaml
optouts:
  - homeDomain: example.com
    note: asked to be removed, 2026-12-07
```

Every entry requires a note: the file is the audit trail, so a removal is never
anonymous or silent.

## What happens next

1. The entry is merged with its note kept.
2. The next scan pass — nominally every 15 minutes — applies it. Nothing else
   has to be touched: the pass marks the anchor opted out in the store.
3. From that pass on, the anchor is:
   - gone from the directory and from every filter and per-SEP list;
   - `404` on `GET /api/anchors/{domain}`, its run history and its score
     history;
   - served as a grey `no data` badge by `GET /badge/{domain}.svg` instead of a
     score;
   - never requested again, by any check.
4. Previously recorded rows stay in the database for the audit trail, but the
   API no longer serves them.

Removal is permanent. A domain in `seeds/optout.yaml` is not scanned again even
if it is still listed in `seeds/anchors.yaml`; opting back in takes an explicit
request.

## What this does not cover

Opting out affects Plumbline only. It does not change anything an anchor's own
`stellar.toml` declares, and it does not affect SDF's
[`@stellar/anchor-tests`](https://github.com/stellar/stellar-anchor-tests) or any
other tool, which you run against your own anchor yourself.

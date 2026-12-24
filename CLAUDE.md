# moot

moot.pub is a Nostr-native two-pane discussion app (Squabbles format), live at https://moot.pub.
Pure client-side SPA on Nostr, no backend. Hosted on GitHub Pages, DNS in Azure.

## Next.js version

This Next.js version has breaking changes; APIs, conventions and file structure may differ from your
training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing code, and
heed deprecation notices.

## Interop invariant

moot is a superset reader and conservative writer: read every threading convention (NIP-10 and
NIP-22), write the conservative one (NIP-22 replies, `kind:1` top-level). When in doubt, add reader
support before writing a new convention. Breaking this silently fragments moot from the rest of
Nostr. Read `docs/design.md` before changing anything that touches Nostr event handling.

## Commands

```bash
npm run dev           # http://localhost:3000
npm run build         # static export to out/, type-checked
node --test *.test.ts # built-in Node test runner
```

Every push to `main` deploys to production. The deploy workflow runs the tests and a failure skips
the deploy; have them green before pushing.

## Where things live

- `docs/design.md`: architecture, interop invariant, anti-spam, ranking, hosting evolution.
- `docs/operations.md`: hosting, DNS, deploy pipeline, Node LTS cadence.
- `README.md`: roadmap (Phases 0-4).

When sources disagree: the live Nostr network and NIP specs, then `docs/design.md`, then `README.md`.
Flag the conflict; don't silently adopt the diverging behavior.

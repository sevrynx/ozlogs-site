# oz.logs public site (deploy repo)

**Live: https://sevrynx.github.io/ozlogs-site/**

This repository only holds the publish pipeline. The site is built from the private source repo `sevrynx/ozlogs`
(`site/`, a pure Dart static site generator) with the live content of the "OZ Logs" Supabase project, then deployed to
GitHub Pages by [`.github/workflows/publish.yml`](.github/workflows/publish.yml). No generated files are committed.

## How a change goes live

1. Khan publishes, edits, unpublishes or deletes a review (or saves settings) in the admin app. A database trigger
   bumps `site_state.changed_at`.
2. Every 10 minutes the **check** job reads `changed_at` with the publishable key and compares it with the deployed
   [`state.txt`](https://sevrynx.github.io/ozlogs-site/state.txt). Equal: the run ends there (a few seconds).
3. Different: **build** checks out `sevrynx/ozlogs` with a read-only deploy key, runs
   `dart run bin/build_site.dart --source supabase --require-og`, which fetches the published reviews, copies their
   photos into `media/` (the site never loads images from Supabase), renders the link preview PNGs with Playwright and
   fails on any broken internal link. **deploy** publishes the result to Pages.

So a publish shows up within about 10 to 15 minutes (schedule delay + ~3 min build).

## Force a rebuild

```sh
gh workflow run publish.yml -R sevrynx/ozlogs-site -f ref=main -f force=true
gh run watch -R sevrynx/ozlogs-site
```

`ref` can be any branch, tag or SHA of `sevrynx/ozlogs`. A webhook can also trigger it:
`POST /repos/sevrynx/ozlogs-site/dispatches` with `{"event_type": "publish", "client_payload": {"force": true}}`.

## Settings

| Name | Kind | Value |
|---|---|---|
| `SUPABASE_URL` | variable | `https://vbfnrtrzqyqlxgthjbaj.supabase.co` |
| `SOURCE_REF` | variable (optional) | branch built by schedule and webhook; default `main` |
| `SUPABASE_PUBLISHABLE_KEY` | secret | `sb_publishable_...` (public by design; RLS limits it to published content) |
| `OZLOGS_SOURCE_DEPLOY_KEY` | secret | private half of the read-only deploy key `ozlogs-site-ci` on `sevrynx/ozlogs` |

The Supabase secret key is never used here.

## Limits and cost

- Free: public repo, so Actions minutes and Pages are free. A skipped check is ~10 s; ~4,300 checks a month.
- GitHub may start scheduled runs late (often 5 to 20 min) and **disables the schedule after 60 days without
  activity in the repo** (deploys do not count). If that happens, re-enable it in the Actions tab or push any commit.
- Pages: 1 GB site size and 100 GB/month bandwidth (soft limits).
- Pages caches files for up to 10 minutes, so a new deploy can take that long to show everywhere.

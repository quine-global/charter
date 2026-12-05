# Charter: every running job on one page, in Forgejo

*Working title. Status: outline, December 2026.*

## Goal

Make it possible to see **every Actions job that's running or waiting**,
across all of a forge's repositories, on one page in Forgejo's web UI:
for a site admin, the whole forge; for an organization's owners, its
repositories; for a user, their own. From there, open any job's log or
cancel it.

## Why

Forgejo only shows jobs one repository at a time (its Actions tab), or one
runner at a time (the runner's page, its recent tasks). Nothing answers
"what is the forge doing right now?" Our own forge, forge.in.quineglobal.com,
runs quine-linux's ISO builds, Aurora's, Dependabot's daily run and the
apps' CI on four runners; to see what's running, waiting or stuck, we
query Forgejo's SQLite database by hand (`action_run_job`, status 5 waiting,
6 running). That needs a shell on the forge and knowledge of its schema,
and it's the only overview there is.

Others have asked for part of it: an admin "cannot pause runner and check
queued actions" ([forgejo#10940](https://codeberg.org/forgejo/forgejo/issues/10940),
open).

## Non-goals

- A new scheduler, or any change to how runners pick jobs.
- History and statistics (run times, failure rates, usage per repository).
  The page shows what's live, and the recently finished for context.
- Gitea first. We run Forgejo, a hard fork since 2024: Gitea's changes no
  longer reach it, nor ours Gitea. A Gitea version would be its own port,
  later, if wanted.
- Anything only an API can do: the API for it exists (below).

## Prior art

| What | Status | What we take from it |
|---|---|---|
| Forgejo's `GET /api/v1/admin/actions/runners/jobs` (and the same under `/orgs/{org}/`, `/user/` and `/repos/{owner}/{repo}/`) | In Forgejo 17 | The query and the scopes: waiting and running jobs, made for autoscalers ([forgejo#5847](https://codeberg.org/forgejo/forgejo/issues/5847)). The page shows what this returns |
| [forgejo#15343](https://codeberg.org/forgejo/forgejo/pulls/15343) | Open PR | A `status` filter on that endpoint, so the page can show finished jobs from the same query |
| Forgejo's runner page (`…/actions/runners/{id}`) | In Forgejo 17 | One runner's tasks, in a table: the layout and the shared template pattern (`templates/shared/actions/`) |
| Gitea's `/api/v1/admin/actions/jobs` and `/admin/actions/runs` | In Gitea main | The same need, met with an API only |
| GitLab's Admin area → CI/CD → Jobs | In production | The page itself: every job on the instance, filtered by status |

The gap: the data and the API are there; no page shows it.

## Design

A **Jobs** tab under Actions, next to Runners and Variables, at the three
levels Forgejo already has them, from one shared template, as runners are:

- **Site Administration → Actions → Jobs**: every repository.
- **Organization settings → Actions → Jobs**: the organization's.
- **User settings → Actions → Jobs**: the user's own.

Each row: repository, run (its title and number), job, status, runner (or,
while waiting, the labels it needs), queued or started, duration, and links
to the job's log. A cancel button where the viewer may cancel it.
Running and waiting by default; a filter for recently finished. Paginated.
The query is the one the API above uses, so no new model code.

## Milestones

### M0: An interim page, without changing Forgejo

A static page that calls the admin API and lists the jobs, on
in.quineglobal.com beside the services console. It needs an admin token,
read-only, minted by an admin (not by an agent on their behalf). Done when:
it shows the same jobs as the database.

### M1: Agree on the design upstream

Propose the design above on forgejo#10940, with a mockup. Forgejo prefers
agreeing on a UI feature before a pull request. Done when: maintainers
agree to the place (the three tabs) and the scope.

### M2: Build it, in a fork

`quine-global/forgejo`, branch from the latest v17 release: the route, the
template, translations (English; the rest through Forgejo's translation
platform), unit tests and an end-to-end test, as Forgejo's runner pages
have. Done when: it passes Forgejo's test suite and shows our forge's jobs.

### M3: Upstream it

A pull request to Forgejo, signed off (DCO), following Forgejo's current
contributing rules, including any on AI-assisted contributions: read them
first. Done when: merged, and in a Forgejo release.

### M4: Run it

Either our own Forgejo image from the fork until the release, or wait for
the release. Done when: forge.in.quineglobal.com has the tab.

### M5 (optional): Gitea

A port to Gitea, if wanted, as its own pull request.

## Open questions and risks

- **Who sees what.** Organization owners see their repositories' jobs; what
  about members with read access, and private repositories in a user's
  list? The API's permission checks are the starting point.
- **Cost on large instances.** Waiting and running jobs are few; "recently
  finished" isn't. Is there an index on status and time, and how far back
  should the filter go?
- **Blocked jobs.** Waiting on `needs:` or a concurrency group, versus waiting
  for a runner: show the difference? forgejo#15343's `runnable` covers the
  second.
- **Our own image.** Running a fork means building and updating Forgejo
  ourselves, as we do Beszel. Worth it until the release, or wait?
- **Upstream appetite.** UI additions need a maintainer to want them;
  forgejo#10940 is the signal to test first (M1).

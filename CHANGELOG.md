# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

Entries prior to 2026-09-19 are back-filled from GitHub Release notes (RT #1484).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [0.9.0] - 2026-11-24

### Changed
- Gatehouse triage gets `review_result`, so a PR whose review job died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed weekly rebuild opens
  an issue instead of only emailing whoever last touched the cron line. A `v*`
  promote now also refuses an image whose `version` label names a different
  release of this repo; each release PR moves this image's label to the new
  version, so a release cut that way passes.

## [0.8.2] - 2026-11-17

### Security

- Bump dnspython 2.9.1 to 2.9.2 in `uv.lock` for CVE-2026-128089
  (GHSA-vvf4-9x63-8xvv, CVSS 7.5): unbounded WKS service numbers in
  `from_text()` could exhaust memory and CPU. It arrives transitively
  through email-validator.

## [0.8.1] - 2026-11-10

### Fixed

- **The container now installs the committed, Dependabot-maintained `uv.lock`
  instead of letting pip resolve dependencies fresh.** The builder stage did
  `pip install .`, which reads only `pyproject.toml`'s floor-pins and lets pip
  pick whatever satisfies them at build time -- versions no test ever ran
  against. A new `lock` stage exports `uv.lock` to a frozen requirements list
  with `uv export --frozen`, and the builder installs that list with
  `--no-deps` before installing the project, also with `--no-deps`, so pip
  cannot re-resolve anything. Part of RT#1564.

## [0.8.0] - 2026-11-09

### Security

- **A body quoted back in an error has the password taken out of it.** RT REST
  1.0 authenticates with `user` and `pass` in the POST body, so a page that
  echoes the request back — a proxy debug page, an SSO interstitial — reflects
  the credential. This matters now because errors quote bodies, which they did
  not before; and `RTApiError` does not scrub, unlike some of the fleet's error
  types, so the redaction happens where the body becomes a message.

  The redaction does not work from a list of spellings. Replacing the password
  and two canonical percent-encodings of it was the first version and it was
  wrong: lowercase hex, an over-escaped unreserved character, `&amp;` for `&`
  in the HTML the page is made of, and a doubly encoded page are all valid and
  none of them are on such a list — and the HTTP Basic header carries the
  password as base64 rather than as itself. Each round normalises instead,
  percent-decoding and then HTML-unescaping, and the base64 of
  `RT_HTTP_USER:RT_HTTP_PASS` is redacted alongside both passwords.
  If a credential is still present at the end, or the body was still unwrapping
  an encoding layer when the decoder gave up, no body goes into the message at
  all — a password one `unquote` short of readable is a password.

### Fixed

- **A response had no size limit at all.** A ticket history with attachments,
  or anything else answering on that URL, was read whole into the process.
  Bodies are now read in bounded pieces under a 10MB cap, measured before each
  chunk is copied in.

- **An error says which site answered, and with what.** It was
  `response.raise_for_status()`, which raises httpx's own exception naming
  neither the URL nor the body. This client follows redirects, so an RT behind
  Cloudflare Access answers from somewhere else entirely — the case that error
  could not describe. Failures now name the method, the full requested URL, the
  status, the content-type and a bounded body snippet, as an `RTApiError`.

### Added

- **The client says what it is.** Requests carry
  `User-Agent: mcp-request-tracker-crunchtools/<version> (+<repo url>)`, with
  the version read from installed package metadata.

### Changed

- Inherits constitution v1.36.0, whose MCP Server profile 1.8.0 states the
  outbound HTTP contract (RT #1601).

## [0.7.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (anyio, authlib, certifi, cryptography, dnspython, fastmcp, joserfc, opentelemetry-api, pydantic-settings, pygments, pyjwt, python-dotenv, requests, urllib3).

## [0.7.0] - 2026-10-20

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [0.6.0] - 2026-10-16

### Changed

- `ticket_id` publishes `minimum: 1` on every tool; `minutes` publishes `minimum: 1` on add-time and `0` on set-time; `time_minutes` publishes `minimum: 0` on the weekly checklist. Out-of-range values now fail schema validation.

## [0.5.0] - 2026-10-10

### Added
- The five tools that only read (`search_tickets`, `get_ticket`,
  `get_ticket_history`, `get_my_open_tickets`, `get_new_tickets`) publish
  `readOnlyHint: true`. A gateway uses it to decide whether an invalid optional
  argument may be dropped or must refuse the call (crunchtools/constitution#35).
- Tests pin every registered tool into `READ_ONLY` or `WRITES`, and check that
  no read-only tool sends RT a `content` form, which is how REST 1.0 writes.

### Changed
- Inherits constitution v1.22.0; the workflow pins and the pre-commit hook rev
  move with it.

### Fixed
- `server.json` said 0.3.0 through the 0.4.0 release; it carries the release
  version again.

### Changed
- Constitution is now a v1.18.0 manifest: only repo-specific facts remain;
  fleet and profile rules apply by reference.
- Constitution validation is pinned via `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [0.4.0] - 2026-03-10

Tagged twice, as both `0.4.0` and `v0.4.0`; the GitHub Release is on the
unprefixed `0.4.0`. Constitution II requires the `vX.Y.Z` form.

### Added
- **New tool: `update_ticket`** — update ticket fields (Subject, Priority, Queue)
  via a single tool call. All fields are optional, so any subset can be updated.
  Wraps the existing `client.update_ticket()` method that was previously only
  used internally. Tool count: 16 → 17. Closes #1.
- All 5 quality gates passed (ruff, mypy, 40/40 pytest, gourmand, container
  build).

## [0.3.0] - 2026-03-02

V2 architecture upgrade.

### Added
- **Two-layer tool pattern**: `server.py` wrappers delegate to pure async
  functions in `tools/tickets.py`.
- **Governance framework**: `.specify/` with constitution, baseline spec, and
  templates.
- **Gourmand quality gate**: zero AI slop violations enforced in CI.
- **Comprehensive tests**: 37 mocked tests covering all 16 tools (up from 10).
- **Pre-commit hooks**: ruff check + format.
- **GitHub issue templates**: bug reports and feature requests.
- 16 tools — Search/View (5): search, get ticket, get history, my open, new
  tickets; Update (5): set owner, set status, resolve, open, take; Time Tracking
  (2): set time, add time; Communication (2): comment (private), reply (visible);
  Creation (1): create ticket; Workflows (1): complete weekly checklist.

## [0.1.0] - 2026-02-15

Initial release of MCP Request Tracker CrunchTools — a secure MCP server for
Request Tracker (RT) ticket management.

### Added
- Full ticket management: search, create, update, resolve.
- Time tracking and workflow automation.
- Secure credential handling with SecretStr.
- Container image at `quay.io/crunchtools/mcp-request-tracker`.

# Contact demo

## Scope and structure
This is a local workshop app, not a production deployment. Keep changes small.
Use Django templates, SQLite, standard Django authentication and local CSS.
Avoid a frontend framework, extra services, or new dependencies without a concrete need.

- `config/`: settings and URL routing.
- `contacts/models.py`, `views.py`: contact data and request handling.
- `contacts/tests.py`, `contacts/test_*.py`: Django tests.
- `contacts/migrations/`: schema changes; never edit an applied migration.
- `contacts/fixtures/demo.json`: synthetic Anna/Ben demo data.
- `templates/` and `static/`: interface and styling.
- `e2e/` and `.github/workflows/`: browser tests and automation when present.
- `openspec/`: requirements and change artifacts when initialized.

## Plan before implementation
Read the relevant code and tests first. Clarify ambiguous acceptance criteria.
Describe observable behavior and failure cases before implementing a feature.
When a change has OpenSpec artifacts, review its proposal, specs, design and tasks
before coding; keep implementation and artifacts consistent.
Do not install or initialize missing workshop stages as an unrelated side effect.

## Test requirements
Every new or changed feature needs automated tests for its behavior and relevant
negative or boundary cases. For a bug fix, first reproduce the bug with a failing
regression test, then fix it. Never weaken an assertion to obtain a green result.
Use two users for access-control tests. Test filtered as well as unfiltered paths.
Test displayed result counts, empty results, invalid input and authentication
where the change affects them. Add browser coverage for important user journeys
when the E2E suite is available; browser tests complement Django tests.
Use isolated fixtures and deterministic tests; never rely on the developer database.

## Security and data
Scope contact access to the authenticated owner, including filtered requests.
Keep Django authentication, CSRF protection, template escaping and safe redirects.
Demo accounts have public passwords: use synthetic data and local/test environments.
Never commit credentials, databases, logs containing contact data, or local secrets.
Do not introduce deliberate bugs unless explicitly requested for an isolated exercise.

## Dependencies and verification
Use uv, commit `uv.lock` with dependency changes and verify locked installs.
Run after changes:

```sh
uv sync --locked
uv run python manage.py check
uv run python manage.py makemigrations --check --dry-run
uv run python manage.py test
```

If the E2E backup is present, also run:

```sh
uv sync --locked --group e2e
uv run --group e2e python -m playwright install chromium
uv run --group e2e python manage.py test e2e.browser_tests
```

Report what actually ran and any failures or unverified behavior. A green suite
only proves its assertions, not overall correctness. Review the diff for unrelated
changes. Keep PRs focused, explain behavior and verification, and leave merging
to the human reviewer. Do not silently repair intentional workshop examples.

Write all workshop-facing UI text, documentation, example notes and new specifications in English. Keep test selectors and expected messages consistent with the English UI.

## Tests

- Use Django's built-in `TestCase` and test client; keep app tests in
  `contacts/tests.py`. Avoid adding a test framework for coverage Django already provides.
- Add or extend tests for behavior changes. For bug fixes, first reproduce the bug
  with a regression test, then verify that the test passes with the fix. Cover the
  class of error rather than only the reported example; do not weaken assertions
  or skip failing tests to make CI pass.
- For contact queries and filters, test multiple users with overlapping tags,
  every supported tag, empty accounts, no matches, and empty or unknown filter
  values. Assert the expected contacts and absence of other users' data in both
  the template context and rendered page.
- Preserve coverage for authentication, safe redirects, and CSRF. Use
  `Client(enforce_csrf_checks=True)` when testing CSRF protection.
- Keep test data fictional and deterministic. Use the demo fixture for workshop
  flows and `setUpTestData` for focused scenarios; never rely on local `db.sqlite3`.
- Run `uv run python manage.py test` and `uv run python manage.py check` after
  changes. For model or migration changes, also run
  `uv run python manage.py makemigrations --check --dry-run` and include required
  migrations. Report commands and results, including any checks that could not run.
- Explicitly requested test-only workshop stages may leave regression tests
  failing. Report the expected failures and keep the implementation unchanged
  until a fix is requested; normal completed fixes must pass the checks.

## Documentation

- Keep `README.md` as the entry point for setup, demo accounts, reset instructions,
  checks, and project structure. Update it in the same change when these details
  or documented behavior change.
- Distinguish the `main` baseline from branch-specific workshop features. Describe
  only implemented behavior and make clear that backup branches are independent,
  not cumulative; do not imply every branch includes every workshop stage.
- Keep commands consistent with uv, `.python-version`, and `uv.lock`. Document
  dependency, migration, or fixture steps when a change requires them.
- Explain non-obvious constraints and decisions concisely. Avoid duplicating code
  or adding separate documents for small changes. Documentation-only changes do
  not need new automated tests.
- Keep shared agent rules in `AGENTS.md`; `CLAUDE.md` references this file.

## Commits and pull requests

- Keep changes focused on one feature or fix and exclude unrelated edits and local
  artifacts such as databases, generated secrets, and virtual environments.
- Use semantic commit messages and PR titles: `type: short imperative summary`,
  with an optional scope, for example `fix: preserve contact ownership` or
  `test: cover tag filter isolation`. Use `feat`, `fix`, `test`, `docs`, `ci`,
  `refactor`, or `chore` as appropriate.
- Use `sg/` for new branch names unless a different name is requested. Preserve
  the workshop's separation between the baseline and feature branches.
- PR descriptions should explain the problem, resulting behavior, relevant test
  coverage, and validation results. Include setup or migration steps and known
  limitations when relevant; keep the title and description aligned with the final diff.
- Keep the Django workflow triggered by `pull_request` so a PR branch push runs
  it once; do not add a duplicate `push` trigger. Verify referenced action releases
  exist when adding or updating CI actions.
- Before declaring a PR ready, check the latest commit's CI results. Clearly label
  intentionally failing test-only workshop stages instead of claiming they pass.
- Address actionable review feedback with regression coverage where appropriate.
  When replying, cite the fix commit and validation results; resolve a thread
  only after its concern has been addressed and verified.

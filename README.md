# Agent factory

Matt Pocock's software factory, copied exactly from his course repo:

- repo `ai-hero-dev/cohort-005-project`
- branch `live-run-through`
- commit `8ffac24` (12-21), his newest version

| Path | What it is |
|---|---|
| `.github/workflows/agent-explore.yml` | `agent:explore` on issues: a read-only look and a comment. An easy call goes on to implement; anything else stops at `needs-a-human` |
| `.github/workflows/agent-implement.yml` | `agent:implement` on an issue: builds it, opens a draft PR, adds `agent:review` |
| `.github/workflows/agent-review.yml` | `agent:review` on a PR: fixes everything a person does not have to decide, comments the decisions |
| `.github/workflows/agent-implement-spec.yml` | `agent:implement-spec` on a spec issue: splits it into tickets and builds them one after another |
| `.sandcastle/agent-workflows/` | the agents' scripts and prompts |
| `.agents/skills/`, `.claude/skills`, `skills-lock.json` | Matt's 29 skills |
| `templates/` | our starting `CODING_STANDARDS.md` and `docs/agents/` files |

Nothing here is ever called at run time. Each project keeps its own copy and runs it on GitHub's free machines. No workflow may `uses:` or check out this repo.

## Set up a project, or bring one up to date

1. Copy everything in the table into the project. Add `package.json`'s dependencies to the project's own `package.json`.
2. Commit that copy alone, unchanged. That commit is the line "this is Matt's".
3. In a second commit, change only what the project's own stack forces:
   - the setup step that installs the project (Matt: `npm run db:migrate`, `db:seed`);
   - the pre-commit hook check (Matt: husky's `.husky/_`);
   - in the prompts, the code folder (`app/modules/`), the "loader", `npm run check`, `npm run build`, `.husky/`;
   - notes about Matt's course app (his unindexed `purchases` tables) are dropped;
   - `.sandcastle/agent-workflows/tsconfig.json` extends `../../tsconfig.json`. If the project has none, write those options inline.
4. Create the four labels once: `agent:explore`, `agent:implement`, `agent:review`, `agent:implement-spec`.
5. Set the secrets `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`, subscription) and `FACTORY_PAT`.

For every line in the second commit, ask one question: "is this here only because the project's stack is different?" If not, it is drift: put Matt's line back.

Worked example, SPM (Python, Windows):

- https://github.com/Jalane520520520/tk-9bca46/pull/178 (review rule and skills)
- https://github.com/Jalane520520520/tk-9bca46/pull/179 (implement-spec)

## Check a project against Matt

```bash
git -C ~/project/cohort-005-course fetch upstream
```

```bash
rm -rf ~/matt-diff/matt && mkdir -p ~/matt-diff/matt && git -C ~/project/cohort-005-course archive upstream/live-run-through .github .sandcastle .agents | tar -x -C ~/matt-diff/matt
```

```bash
diff -rq ~/matt-diff/matt/.sandcastle <your project folder>/.sandcastle
```

The full steps are in Galaxy: `Project/deal_0929_SPM方总/notes/how-to-diff-with-matt.md`.

## Update this repo when Matt moves on

Find his newest branch:

```bash
git -C ~/project/cohort-005-course for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/remotes/upstream | head -3
```

Copy the paths in the table from that branch over these ones, change nothing, and name the commit after his branch and commit.

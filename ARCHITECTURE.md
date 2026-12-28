# How subvectors works

A plain-language tour, for picking the project back up after time away.

## The one thing to hold onto

**subvectors is not a tool. It is a pile of test data.**

That is the single most confusing thing about it, so it's worth saying plainly. There is Python in
this repo, but the Python is *not the product* — it exists only to prove the data is correct. The
product is the JSON in `vectors/`.

The closest analogy: a **standard test fire** used to certify smoke detectors. It isn't a smoke
detector and doesn't compete with any. It's the thing you test detectors *against*.

## The problem it exists for

When a CI pipeline authenticates to a cloud, the entire security boundary is one string comparison:
the token's `sub` claim versus an admin-written matching rule.

```text
   subject (what the pipeline presents)      condition (the admin's rule)
   repo:acme/payments-api:pull_request   vs   repo:acme/payments-api:*
```

The catch: **that comparison means different things to different clouds.** The same rule is a
wildcard glob to AWS `StringLike`, dead literal text to AWS `StringEquals`, dead literal text to
classic Azure FIC, and a typed expression to GCP.

Every security scanner (Checkov, Prowler, Wiz, …) has to re-implement this comparison, and they all
work it out alone from prose docs. They get it wrong. subvectors is a **shared answer key** so they
don't have to guess — and so their mistakes become visible.

Crucially it **grades scanners rather than competing with them**. A new scanner is a new *consumer*
of the corpus, not a rival. Same reason Wycheproof tests everyone's crypto.

## What a vector is

One vector is one falsifiable test case. From `vectors/github-aws.json`:

```json
{
  "id": "gh-aws-pull-request-subject",
  "issuer": "github",
  "subject": "repo:octo-org/octo-repo:pull_request",
  "condition": { "consumer": "aws-stringlike", "claim": "sub", "pattern": "repo:octo-org/octo-repo:*" },
  "expect": "match",
  "judgment": {
    "grade": "dangerous",
    "reason": "The condition admits the pull_request subject, so unreviewed code proposed in a pull request can assume the role before it lands on any protected branch.",
    "patterns": ["pull-request", "wildcard-suffix"]
  },
  "status": "observed",
  "sources": [
    "https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect",
    "https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services"
  ]
}
```

(Its `description` and `observation` fields are left out here.)

Read it as: *"an issuer minted this subject; an admin wrote this rule; here is whether they match;
here is whether the rule is safe; here is the doc that proves it."*

Three separable layers, deliberately kept apart:

1. **Grammar** — is the subject well-formed for its issuer?
2. **Match** — does it satisfy the condition? *Mechanically checkable.* The matcher decides this.
3. **Judgment** — is the condition *safe*? *A human opinion with a citation.* The matcher never
   reads it, so a consumer who disagrees with a grade can strip judgment and still use layers 1–2.

Two fields carry the honesty:

- **`sources`** — every vector cites a primary source. Required by the schema.
- **`status`** — `documented` (derived from docs) vs `observed` (confirmed against a real
  issuer/cloud; an `observed` vector must carry an `observation` block with method, date and
  verbatim evidence — the schema enforces it). The `observed` vectors are all in `github-aws`, by
  two methods: the AWS IAM policy simulator, dated 2026-08-31, and tokens a GitHub Actions run minted
  on 2026-10-08 — **no token exchange has been observed on any cloud**. The live split is in the README's generated
  [Coverage](README.md#coverage) block (never hardcoded here — it went stale the first time).

## The files

```text
vectors/           <- THE PRODUCT. One JSON suite per issuer x cloud (counts: README Coverage). CC0.
  github-aws.json        one file per (issuer x cloud) pair
  github-azure.json      github/gitlab/bitbucket/circleci/terraform x aws/azure/gcp
  ...
  schema/                JSON Schema every vector must validate against
  LICENSE                CC0-1.0 - copy these freely, no attribution needed

src/subvectors/    <- THE ORACLE (wc -l src/subvectors/*.py for its size). Proves self-consistency.
  matcher.py             satisfies(subject, condition) -> bool. The entry point.
  cel.py                 mini CEL evaluator (GCP conditions are CEL expressions)
  ffl.py                 mini expression evaluator (Azure flexible FIC, preview)
  github.py              GitHub subject grammar (legacy + immutable @id formats)
  gitlab.py              GitLab subject grammar (project_path + project_id forms)

tests/             <- THE PROOF.
  test_vectors.py        runs EVERY vector through the matcher, asserts `expect`
  test_matcher.py        unit tests for the matching semantics
  test_cel.py            CEL evaluator tests
  ...

docs/
  JUDGMENT-CATALOG.md    the graded over-permission patterns
```

## How the matcher works

`matcher.py` answers exactly one question: **does subject S satisfy condition C?**

Each `condition` names a **consumer** — which cloud's matching rules to apply:

| Consumer | Semantics |
|---|---|
| `aws-stringlike` | Glob. `*` = any characters, and it **spans `/` and `:`** — which is precisely why `repo:org/*` admits every repo in the org. |
| `aws-stringequals` | Exact equality. `*` is a literal character, so `repo:org/*` matches *nothing real*. |
| `azure-fic-exact` | Exact equality too — classic Azure FIC supports no wildcards at all. Opposite of AWS `StringLike`, from an identical-looking config. |
| `gcp-cel` | Not a string comparison. A CEL expression over the whole claim set, evaluated by `cel.py`. |
| `azure-fic-flexible` | Azure's preview expression language; wildcards are back. Evaluated by `ffl.py`. |
| `aws-all` | A composite: a full IAM Condition block, ANDing several AWS sub-conditions. |

Two behaviours worth remembering because they're where real bugs live:

- **Values are OR'd (AWS only).** A condition may carry a *list* of patterns, and IAM ORs them — so
  **one loose value poisons an otherwise tight list.**
- **Unsupported consumers raise, never return False.** A vector can never pass by being silently
  unmatched.

## How to run it

```bash
pytest -q        # runs every vector through the matcher
```

That's the whole loop. If a vector's `expect` disagrees with the matcher, the suite goes red — so
either the vector is wrong or the matcher is. Nothing else to start; there's no server, no CLI, no
cloud account.

## What it deliberately does NOT do

Guardrails, not gaps. See the Scope section of `CONTRIBUTING.md`.

- **Not a scanner, not a PR gate, no reachability graphs.** That was the original `oidc-reach` plan
  and it was **killed on 2026-07-05** — the value decayed on a ~6-month incumbent fuse. If you find
  a doc still describing this project as a "PR gate," that doc is stale.
- **No runtime dependencies.** A consumer should be able to read or vendor the oracle, not have to
  trust a package.
- **It does not depend on subcheck** and never will. subcheck consumes *these* vectors as test
  fixtures; the arrow points one way. An answer key can't depend on one of its students.

## How success is measured

**Bugs found and upstream PRs merged.** Not vector count.

Vectors added is an *input*. A tranche that surfaces no bug and no adoption is a signal to stop, not
progress. Cataloguing for its own sake is the named failure mode ("the librarian trap") — see
`ROADMAP.md`.

## Known issues

Recorded here so they aren't rediscovered later (from the 2026-07-30 verification pass).
Still open:

(none currently open)

Resolved:

- **Azure "fails silently, no error" was only half right. FIXED 2026-08-25** — *creation* of a FIC
  is unvalidated and silent, but *token exchange* returns `AADSTS700213`. Corrected in
  `matcher.py` and in every affected `github-azure` / `gitlab-azure` vector, including one that
  attributed the false claim to Microsoft ("per Microsoft the exchange fails with NO error") and a
  suite description that quoted "You won't get an error, the exchange fails without error" as if
  sourced. The six vectors that now name the error code cite the Entra error-codes reference, and
  a regex guard asserted no "error-free exchange" phrasing survives anywhere in the corpus or the
  matcher.
- **The same "no error" claim had two GCP twins. FIXED 2026-10-08** —
  `gh-gcp-name-pin-breaks-on-rename` said deployments stop "with no error" and
  `gh-gcp-classic-sub-immutable-break` said the credential is "silently rejected". GCP's STS
  refuses a credential whose attribute condition is false and says so: Google's reference reads
  "If the attribute condition evaluates to true for a given credential, the credential is
  accepted. Otherwise, the credential is rejected", and the response text is "The given credential
  is rejected by the attribute condition". What is silent is write time, same as Azure. The 08-25
  guard was a one-off sweep phrased for Azure, which is how these survived it;
  `tests/test_vectors.py::test_no_vector_claims_an_error_free_rejection` now runs on every suite
  in CI.
- **README implied a `documented` vs `observed` mix. FIXED 2026-08-25** — the split is now
  GENERATED into the Coverage block by `scripts/coverage.py` (133 `documented` / 0 `observed` at
  the time of that fix, with an explicit note that no vector was observed yet), and CI fails when
  that block is stale, so the claim cannot drift from the corpus again. Read the current split
  from the block, not from this line.

- **`RepoSegment.immutable` in `github.py` used `or`. FIXED 2026-08-18** — it is now `and`, since
  GitHub emits `@id` on both segments or neither, so a one-sided subject is *malformed*, not
  immutable. The branch was reachable (both id groups in `_REPO_RE` are independently optional, so
  one-sided input parses); it is now covered by two unit tests. **subcheck had the identical bug
  and fixed it first**: `decoder.py` shipped `"immutable" if (owner_id or repo_id) else "legacy"`
  in `34a42ce` (2026-07-21) and corrected it to a three-state `immutable`/`malformed`/`legacy`
  classification in `423964f` (2026-07-30). This repo lagged that correction by three weeks; the
  two now agree on every input shape. `immutable` stays a two-state boolean here, so a one-sided
  subject reads the same as a legacy one; `owner_id`/`repo_id` still distinguish them.

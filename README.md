# subvectors

[![PyPI](https://img.shields.io/pypi/v/subvectors)](https://pypi.org/project/subvectors/)
[![CI](https://github.com/Dashtid/subvectors/actions/workflows/ci.yml/badge.svg)](https://github.com/Dashtid/subvectors/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/Dashtid/subvectors/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://github.com/Dashtid/subvectors/blob/main/pyproject.toml)

An answer key for security scanners: 163 test vectors that say which CI/CD jobs a cloud's trust rule
lets in, each with its source.

When a CI/CD job signs in to AWS, Azure or Google Cloud with an OIDC token, one comparison decides
who gets in: the token's claims, above all the subject (`sub`), against a rule an admin wrote in the
cloud. AWS allows wildcards in that rule, an Azure federated identity credential (FIC) normally has
to match exactly, and Google Cloud evaluates an expression. Security scanners have to judge all
three, and some get it wrong.

Each vector holds a token subject, a rule, whether the two match, and the source for that. 139 of
them also grade how safe the rule is:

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

This is `gh-aws-pull-request-subject` from
[`vectors/github-aws.json`](https://github.com/Dashtid/subvectors/blob/main/vectors/github-aws.json),
without its `description` and `observation` fields.

AWS's policy simulator confirmed 11 of the 163 answers. For 5 more, real GitHub tokens confirmed what
GitHub puts in the token, but not how AWS matches it. The other 147 are derived from the vendors'
documentation, one of them on a point it leaves open, and no full sign-in was tested.

> **Finished.** 0.7.0 is the final release. It stays on [PyPI](https://pypi.org/project/subvectors/)
> with every vector inside, and the vectors are free for any use (CC0). The repository is archived
> and takes no issues or pull requests;
> [ROADMAP.md](https://github.com/Dashtid/subvectors/blob/main/ROADMAP.md) has the reasoning.

## Why it is needed

[Checkov](https://github.com/bridgecrewio/checkov), a widely used scanner for infrastructure code, has
four checks that read the subject in these rules. According to its source code on 2026-12-28 (commit
[`b197053`](https://github.com/bridgecrewio/checkov/blob/b19705339a749f00dd5c842777dc066990cb5920/checkov/common/util/oidc_utils.py)),
they treat three kinds of subject like this:

- `repo:org/*` lets any repository in the organization assume the role. The two AWS checks
  (`CKV_AWS_358`, `CKV_AWS_393`) PASS it on purpose; the vectors grade it dangerous.
- `repo:org/repo:pull_request` lets in code that nobody has reviewed yet. The AWS checks, the Azure
  check (`CKV_AZURE_249`) and the Google Cloud check (`CKV_GCP_125`) PASS it.
- `repo:owner@123456/name@456789:...` is the format GitHub gives every repository created after
  2026-07-15. All four checks FAIL it, however tight the rule is, because their pattern for the
  owner's name has no `@`.

It is not only Checkov.
[CVE-2026-82856](https://www.cve.org/CVERecord?id=CVE-2026-82856) is the same kind of miss in
`@hulumi/policies`, a set of policy checks for Pulumi: before version 1.3.2, an operator such as
`ForAnyValue:StringLike` hid a wildcard `sub` from its check of AWS trust policies. The vectors grade
that case too.

What came of it so far:

- Cartography, an open-source tool that maps infrastructure and how its parts connect, merged my pull
  request [#3088](https://github.com/cartography-cncf/cartography/pull/3088) on 2026-10-26. It now
  reads the conditions of a trust policy, which it skipped before.
- Three fixes of mine for Checkov are open and, as of 2026-12-28, still waiting for review:
  [#7610](https://github.com/bridgecrewio/checkov/pull/7610) for the new format,
  [#7627](https://github.com/bridgecrewio/checkov/pull/7627) for `pull_request` on Azure, and
  [#7665](https://github.com/bridgecrewio/checkov/pull/7665) for rules with several values.
- In [someone else's set of 30 test cases](https://github.com/harshit3355/gh-oidc-trust-fixtures),
  #7610 takes Checkov's false alarms from 8 to 0. Two loose rules that had failed only because of the
  same bug then pass.

The formats keep changing: GitHub has the new one above, and Azure has flexible FIC expressions in
preview. GitLab, Bitbucket and CircleCI each have a format of their own. Every scanner works out the
rules again from the documentation, and one set of test vectors with sources saves each of them that
work.

## What a vector says

There are three layers. The example at the top shows the second (`expect`) and the third
(`judgment`); the first has no field of its own:

1. **Grammar** — is the subject well-formed for its issuer (classic AND immutable GitHub formats)?
2. **Match semantics** — does it satisfy the consumer's condition (AWS `StringLike`/`StringEquals`
   globbing, Azure FIC exact match + flexible expressions, GCP CEL)?
3. **Judgment** — is the condition safe? Graded findings for the patterns that matter:
   `pull_request` subjects, unprotected refs, wildcarded repos/orgs, missing `aud` pinning. The
   graded patterns are a stable, citable vocabulary — see
   [`docs/JUDGMENT-CATALOG.md`](https://github.com/Dashtid/subvectors/blob/main/docs/JUDGMENT-CATALOG.md).

Every vector carries a source citation and a provenance status — `documented` (derived from
primary documentation) or `observed` (checked against a live service); [Coverage](#coverage) has the
split. A small, dependency-free Python reference matcher (pytest) passes the suite — it is a
correctness oracle, not a product.

## Coverage

<!-- COVERAGE:START (generated by scripts/coverage.py -- run `python scripts/coverage.py --write`) -->

**14 suites - 163 vectors** across 5 issuers and 6 consumer semantics.

Vectors by issuer x cloud-consumer semantics:

| Issuer | aws-stringlike | aws-stringequals | aws-all | azure-fic-exact | azure-fic-flexible | gcp-cel | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `github` | 18 | 31 | 7 | 10 | 12 | 12 | **90** |
| `gitlab` | 5 | 5 | 6 | 6 | 6 | 6 | **34** |
| `bitbucket` | 1 | 2 | 3 | - | - | - | **6** |
| `circleci` | 4 | - | 4 | - | - | 6 | **14** |
| `terraform-cloud` | 3 | 3 | 1 | - | 6 | 6 | **19** |
| **Total** | **31** | **41** | **21** | **16** | **24** | **30** | **163** |

Suites:

- `bitbucket-aws` 0.1.0 - 6 vectors
- `circleci-aws` 0.2.0 - 8 vectors
- `circleci-gcp` 0.1.0 - 6 vectors
- `github-aws` 0.9.0 - 56 vectors
- `github-azure-flexible` 0.2.0 - 12 vectors
- `github-azure` 0.1.0 - 10 vectors
- `github-gcp` 0.1.1 - 12 vectors
- `gitlab-aws` 0.2.0 - 16 vectors
- `gitlab-azure-flexible` 0.2.0 - 6 vectors
- `gitlab-azure` 0.1.0 - 6 vectors
- `gitlab-gcp` 0.1.0 - 6 vectors
- `terraform-aws` 0.1.0 - 7 vectors
- `terraform-azure-flexible` 0.1.0 - 6 vectors
- `terraform-gcp` 0.1.0 - 6 vectors

Judgments: 34 safe - 53 caution - 52 dangerous - 24 ungraded (mechanical no-match / contrast vectors carry no safety grade).

Provenance: 147 `documented` - 16 `observed`.

<!-- COVERAGE:END -->

`observed` means checked against a live service. That is 16 of the 163 vectors, all of them in the
`github-aws` suite:

- 11 against the AWS IAM policy simulator (`iam:SimulateCustomPolicy`, with five `iam:CreateRole`
  probes recorded behind one of them).
- 5 against tokens from a real GitHub Actions run on 2026-10-08. They show what GitHub puts in the
  token; how AWS matches it is still only `documented`.

No token exchange has been observed, on AWS or on any other cloud: the simulator judges a policy
against a claim value you hand it, and the GitHub probe mints a token that nobody presents. Each
observed vector links a transcript under
[`observations/`](https://github.com/Dashtid/subvectors/tree/main/observations) with the exact
request and what came back (for GitHub, the token's decoded claims; the signed token was never
stored), so the claim can be checked without an AWS or GitHub account.

## Install

```bash
pip install subvectors
```

Needs Python 3.11 or newer.

The wheel ships the entire corpus, so a consumer pins a versioned artifact
instead of vendoring JSON by hand:

```python
from subvectors import corpus

corpus.suite_names()                 # ['bitbucket-aws', ..., 'terraform-gcp']
corpus.load_suite("github-aws")      # one suite, parsed
corpus.load_schema()                 # the JSON Schema the suites validate against
```

Prefer no dependency at all? The vectors are plain JSON under `vectors/` —
clone and read. The corpus itself is CC0 (`vectors/LICENSE`).

The tests run offline in pytest against the JSON files, so no cloud account is needed.

## Why an answer key instead of another scanner

There are already several tools in this area, such as GitHound and Prowler, and a set of test vectors
does not compete with them. A scanner keeps its own matching code and can use the vectors in its
tests, the way cryptography libraries use the test vectors of Wycheproof.

## Why this project exists (for me)

To understand these trust rules properly, on AWS and on Azure. Writing a test case with a source for
each rule forces me to understand the rule first.

## License

Two licenses, so that the vectors can go into any tool's tests:

- **Vector data (`vectors/`) — CC0-1.0** (public-domain dedication). Put the vectors in your tool's
  test suite; no attribution is needed. See
  [`vectors/LICENSE`](https://github.com/Dashtid/subvectors/blob/main/vectors/LICENSE).
- **Everything else** (the reference matcher, schema, docs) **— Apache-2.0**. See
  [`LICENSE`](https://github.com/Dashtid/subvectors/blob/main/LICENSE).

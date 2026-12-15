# Security Policy

## Reporting a vulnerability

Our [Intigriti bug bounty program](https://app.intigriti.com/programs/lightspark/lightsparkpublicbugbounty/detail)
is open. **Submit all vulnerability reports through Intigriti.**

If you are having problems with Intigriti and cannot submit a report there for any reason,
you may email an **encrypted** report to <security@lightspark.com> using the instructions below.
This exception applies only to **critical vulnerabilities that can cause users to lose funds**.

**After December 15, 2026, reports submitted by email instead of through Intigriti are
ineligible for a bug bounty payout unless they meet this exception.**

## Sending an encrypted report by email

Keep vulnerability details out of the subject line. Use:

```
Critical Security report - <GitHub username>
```

Fill in this template, then encrypt the entire report and any attachments with our
[PGP key](#our-pgp-key). Never send vulnerability details in plaintext.

```
Reporter:            <name or handle, and how you want to be credited>
Contact:             <email, plus your PGP public key so we can reply encrypted>
Affected component:  <e.g. signing operator, JS SDK, SSP, a specific endpoint or host>
Severity:            <your rating, and why you rate it there>

Summary:
  <two or three sentences: what is broken and what it lets an attacker do>

Reproduction:
  <numbered steps with the exact requests, inputs, keys, or transactions used.
   Say which network you tested against: regtest, signet, testnet, or mainnet.>

Impact:
  <what an attacker gains: funds at risk, whose funds, under what preconditions,
   and whether it needs a malicious operator or other privileged position>

Proof of concept:
  <code, transcript, transaction IDs, or a link. Attach files if that's easier,
   encrypted to the same key.>

Disclosure:
  <any deadline you intend to hold us to, and whether you've told anyone else>
```

## Our PGP key

The RSA-4096 key for <security@lightspark.com> expires on **December 31, 2027 at 23:59:59 UTC**.

Fingerprint:

```
639D 39B0 69F8 C0A2 FB2D  CD3E C63C 7AB0 E7C6 6F92
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
VpgR9c71KmTYaWHQnWzfQdLq/9n0
=rKLP
-----END PGP PUBLIC KEY BLOCK-----
```

Save the public key block as `lightspark-security.asc`. Check that the fingerprint matches
before importing the key:

```bash
gpg --show-keys --fingerprint lightspark-security.asc
```

If it matches, encrypt your report using the full fingerprint:

```bash
gpg --import lightspark-security.asc
gpg --encrypt --armor --recipient 639D39B069F8C0A2FB2DCD3EC63C7AB0E7C66F92 report.txt
```

Send `report.txt.asc`, not `report.txt`. Encrypt each attachment the same way.

## Out of scope

| Category | Details |
|---|---|
| Attacks requiring a malicious signing operator or malicious SSP operator | Spark's trust model assumes at least one honest operator, so attacks that need an operator to misbehave are excluded for now. |
| Denial of service | Do not run anything that could affect the availability of our systems without written authorization from us, request floods included. |
| Known vulnerable dependencies, without a PoC | Tell us how the vulnerability is reachable and exploitable in our code. A version number from a scanner is not a report. |
| `support.lightspark.com` and `support@lightspark.com` | Probing them or mailing them about bugs can disqualify you from rewards. |
| Assets not explicitly in scope | See the Intigriti program for the current asset list. |

Intigriti's Core Ineligible Findings also apply.

## Rules

- If we cannot reproduce the bug from your report, it is not eligible for a reward.
- One vulnerability per report, unless you have to chain several to show real impact.
- On duplicates, the first reproducible report wins. Several bugs sharing one root cause get one
  bounty.
- Do not violate anyone's privacy, destroy data, or degrade our service. Only touch accounts you
  own or have written permission to test.
- Do not discuss a vulnerability outside the program without our written consent, including
  after we've fixed it.

## Testing Spark

Test against regtest or signet, not mainnet. The repository ships a full local environment (see
the README and `run-everything.sh`) with bitcoind, Postgres, three signing operators, and an
SSP. Build your proof of concept there.

Nothing you run against mainnet operators should move real funds or degrade the network for
anyone else.

## What we're most interested in

Bugs that break custody or availability of funds:

- Any path that lets a party spend a leaf they do not own, or spend one twice
- Broken key tweaking or key splitting, where old key material stays usable after a transfer
- Missing or incorrect authorization on user-facing gRPC handlers: one user acting on another's
  resources
- Timelock ordering bugs that let a previous owner exit ahead of the current one
- Races and TOCTOU in multi-step database operations, especially around leaf locking
- Anything that breaks unilateral exit, so a user cannot recover funds when the operators stop
  responding
- Token (BTKN) supply bugs: minting, burning, or freezing outside the issuer's authority

## Supported versions

Spark is continuously deployed and operators run the current release, so fixes land on the live
network, not in backported branches. For the client SDKs, report against the latest published
version. We do not patch older ones.

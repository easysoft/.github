# Security Policy

## Supported Versions

We provide security fixes for three release lines at any time:

- The latest stable release
- Two active LTS releases

When an LTS line reaches end of support, the next LTS release enters the
supported set. Older LTS lines are no longer guaranteed security fixes.
Only the latest patch release within each supported line receives security
updates.

| Version | Type          | Status    |
|---------|---------------|-----------|
| 23.1    | Latest stable | Supported |
| 21.7.9  | LTS           | Supported |
| 18.13   | LTS           | Supported |

If your version is not listed above, it is no longer supported for security
fixes. We recommend upgrading to a supported LTS or the latest release.

This table is updated when the supported release lines change.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
pull requests, or forums.**

Use one of the following private channels:

- **Preferred: GitHub Private Vulnerability Reporting**
  Go to the repository’s **Security** tab and click **“Report a vulnerability”**.
  This creates a private advisory visible only to you and the maintainers.

- **Alternative: email**
  `[liugang@chandao.com]`
  This should be a shared security alias monitored by the ZenTao security team.
  Please do not send reports to an individual maintainer’s personal inbox.

### What to include

A useful report should include, where applicable:

- Affected ZenTao version and component/module
- Clear description of the issue and the impact you observed
- Steps to reproduce, with a proof of concept if safe to share
- Any known prerequisites or limitations
- Suggested mitigation or fix, if you have one

## Response Window

We aim to acknowledge security reports within **5 business days**.

For confirmed vulnerabilities, we aim to publish a fix and advisory within
**30 days** of confirmation. More complex issues may take longer; if so, we
will communicate an updated ETA and keep the reporter informed.

## Scope

**In scope:**

- The ZenTao codebase and released artifacts
- Permission and data-access controls in supported versions
- Authentication, session management, and other security-relevant components

**Out of scope:**

- Vulnerabilities in third-party dependencies — please report those upstream;
  we will track the fix
- Social engineering, physical security, or attacks requiring physical access
- Denial-of-service findings without a novel vector
- Issues that require an administrator account or configuration changes that
  are already documented as security-relevant

## Attribution & Disclosure

We follow **coordinated disclosure**. Public disclosure happens after a fix
ships, or 90 days from the original report, whichever is earlier, unless we
agree on a different timeline with the reporter.

**Credit:**

We are happy to publicly acknowledge reporters who wish to be credited. If
you would like credit, please tell us the name and link you want us to use.
We can include the acknowledgment in:

- The `安全修复` section of [doc/CHANGELOG](doc/CHANGELOG) for the release
  containing the fix, and/or
- The Security Acknowledgements section in this file.

Our GitHub release notes link to `doc/CHANGELOG`; security fixes and reporter
acknowledgements are listed there under `安全修复`.

**No monetary bounty:**

ZenTao does not currently offer a monetary bug bounty. We appreciate reports
regardless, and we will credit reporters who request it.

## Safe Harbor

We will not pursue legal action against researchers who act in good faith and
follow this policy when reporting vulnerabilities. This safe harbor does not
apply to researchers who violate this policy, access data beyond what is
necessary to demonstrate a vulnerability, or cause harm beyond what is
required for a proof of concept.

## Security Acknowledgements

We thank the following researchers for responsibly reporting security issues:

- kta1kri - [https://github.com/kta1kri](https://github.com/kta1kri)
- 云声 - [https://github.com/Gum29](https://github.com/Gum29)
- dakekoputa - [https://github.com/dakekoputa](https://github.com/dakekoputa)
- Khan Lee - [https://github.com/khanwhlee](https://github.com/khanwhlee)
- X-Cotang - [https://github.com/X-Cotang](https://github.com/X-Cotang)
- 唐嘉言 - [TangGiayan](https://github.com/TangGiayan)
- xspear666-afk - [https://github.com/xspear666-afk](https://github.com/xspear666-afk)
- Muqaram Majid - [https://linkedin.com/in/muqaram-majid](https://linkedin.com/in/muqaram-majid)
- 余悸
- 疏狂
- include
- chupeng
- maidou93
- 果壳肥肥鼠
- Haobo Huang(NitroHex Security LLC)
- Rongen Wang(NitroHex Security LLC)

Additional acknowledgements will be added as reports are confirmed and fixes
are released.

# Security Policy

This policy covers all [Verbb plugins](https://verbb.io/craft-plugins) for Craft CMS, along with the shared packages they use, such as Verbb Base and Verbb Auth.

## Reporting a Vulnerability

Please report vulnerabilities privately. Don't open a public issue, discussion or pull request, because that discloses the problem before other sites can be updated.

The best way to report one is through GitHub. Open the affected plugin's repository, go to the **Security** tab and click **Report a vulnerability**. Only you and our team can see the report. If you can't use GitHub, email `web@verbb.io` with a descriptive subject line.

If you think an existing public issue is a security problem, email us the link and a short explanation rather than commenting on it.

### What to Include

- The plugin, its version, and the Craft and PHP versions you tested with.
- Who can exploit the issue, such as an anonymous visitor, any logged-in user, or a control panel user with a particular permission.
- What they gain by exploiting it.
- Any settings the site needs for it to work.
- Steps to reproduce it on the plugin's latest release.
- Whether the issue is public or known to anyone else.

Please only test against Craft sites you own or have permission to test.

### What Happens Next

We'll acknowledge your report within one business day, and send a more detailed response within 7 days with the next steps. We'll then confirm the issue, decide its severity, and keep you informed while we work on a fix. We may ask you to check the fix before it's released.

## Supported Versions

| Plugin version | Security fixes |
| --- | --- |
| Latest major version | All severities, most serious first |
| Older major versions for Craft 3, 4 and 5 | Critical and high severity, where we can fix the issue without breaking existing sites |
| Versions for Craft 2 | None |

Fixes are only made to the latest release of each major version, so keep your plugins up to date. Plugins marked as deprecated in their README no longer receive updates.

## Severity

We decide severity based on who can exploit an issue, what they gain, and what else needs to be true for it to work.

| Severity | What it means | When to update |
| --- | --- | --- |
| Critical | Anonymous visitors or ordinary users can seriously compromise a site or its data, with no unusual setup | As soon as possible |
| High | A serious impact that needs a logged-in user, a particular setting or other conditions | Within 30 days |
| Moderate | A limited impact, or one that needs specific permissions or an unusual setup | Within 90 days |
| Low | Little impact, or very difficult to exploit | When convenient |

Sites that take payments or store personal information should update sooner.

## Disclosure

Security fixes are listed in the plugin's changelog with their severity. When a fix has a GitHub security advisory, the changelog entry includes its ID.

We publish the full advisory 30 days after the release that contains the fix, to give sites time to update. We may publish it sooner if the issue is already public or being exploited. Please don't share details of the issue before the advisory is published.

## Scope

We don't treat these as vulnerabilities:

- Issues that need an administrator account, or that rely on `allowAdminChanges` being enabled in production.
- Issues in Craft itself, which should go to [Craft CMS](https://craftcms.com/security).
- Issues in third-party plugins or libraries, unless the way our plugin uses them creates the problem.
- Issues caused by a site's own templates, modules or server configuration.
- Issues that only affect outdated versions of a plugin, Craft or PHP.
- Behaviour that our documentation describes as intended.
- Results from automated scanners without a demonstrated impact.

A flaw that lets someone gain administrator access is in scope.

## Credit and Rewards

We credit reporters in the published advisory, unless you ask us to keep your name confidential. We don't offer payment for reports.

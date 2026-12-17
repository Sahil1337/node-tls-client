# Security Policy

## Supported versions

Only the latest release of node-tls-client gets security fixes. Upgrade to it before reporting.

| Version | Supported |
| ------- | --------- |
| 2.2.x   | Yes       |
| < 2.2   | No        |

## Reporting a vulnerability

**Do not open a public issue.** Report it privately through [GitHub's private reporting form](https://github.com/Sahil1337/node-tls-client/security/advisories/new) (the repository's **Security** tab, then **Report a vulnerability**).

Include:

- the node-tls-client version, Node.js version and operating system
- what an attacker can do, and the steps or a small script that show it
- any fix you have in mind

You should get a first reply within a week. Once a fix is released, the advisory is published and you are credited, unless you'd rather not be.

## Native library

Requests go through the native library built from [bogdanfinn/tls-client](https://github.com/bogdanfinn/tls-client). If the problem is in that library itself rather than in how node-tls-client uses it, report it to that project as well.

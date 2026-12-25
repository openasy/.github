# Security

## Report a vulnerability

Report it privately on GitHub: open the repository of the product, then **Security**, **Report a vulnerability**. Only
the maintainers see the report. If you are not sure which product it is in, use the closest one.

Please do not open a public issue, pull request or discussion for it.

Say what you can of these:

- the product and its version (its About page names it), and how it is set up
- what someone can do with it, and what they need for that
- the steps, or a small example, that show it
- whether it is already public or used

You may test against your own install. Do not test against other people's.

## What happens next

- You get an answer within 3 business days.
- We say whether we can reproduce it, how serious we think it is, and keep you posted in the report.
- A fix goes into a new patch release of the product. For a critical problem we aim for 72 hours.
- Once the fix is out, we publish an advisory that names you, unless you would rather not be named.

## Which versions get fixes

The latest release of each product. You can upgrade to it from any earlier version: the database migrates by itself.

## What we publish with a release

Images are signed with cosign and carry an SBOM and SLSA provenance, so you can check that an image was built from its
source. How to check one is on the site: https://openasy.github.io/

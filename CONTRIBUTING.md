# Contributing

Thank you for helping. A bug report with clear steps is as useful as code.

## Before you write code

- **A bug:** open an issue with the version, what you did, what happened and what you expected.
- **A small fix:** open a pull request straight away.
- **Something larger:** open an issue first. Decisions that shape every product are written down in the
  [decision records](https://github.com/openasy/openasy.github.io/tree/main/docs/decisions), and a change that goes
  against one starts with changing the record.
- **A security problem:** do not open an issue. See [SECURITY.md](./SECURITY.md).

## Set up

You need the Node version in `.nvmrc`. In most repositories:

```bash
npm ci
npm run lint && npm run format:check && npm run typecheck && npm test && npm run build
```

CI runs the same commands. The repository's README says how to run the product on your computer.

## A pull request

- does one thing, and says why
- comes with a test that fails without it
- has no new dependency unless it is needed, and only one whose licence fits AGPL-3.0 and Apache-2.0
- keeps English, Turkish and German in step when it changes words on a screen; say so if you need help with one
- does not change old database migrations: a change is a new one at the end

## Licence of what you send

You keep the copyright. Your change is under the licence of the repository it goes into: AGPL-3.0 for products and
agents, Apache-2.0 for `ui`, `auth` and the site. Add a `Signed-off-by` line to each commit (`git commit -s`): it says
that you wrote the change or may pass it on, as the [Developer Certificate of Origin](https://developercertificate.org/)
puts it.

## Being decent

Be kind and stay on the subject. Maintainers may hide comments and block accounts that are not.

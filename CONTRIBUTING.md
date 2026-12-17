# Contributing

Thanks for helping out. Bug reports, fixes, docs and examples are all welcome.

## Before you start

- **Bugs and features**: [open an issue](https://github.com/Sahil1337/node-tls-client/issues/new/choose) first, so we can agree on the change before you spend time on it. Small fixes (typos, docs) can go straight to a pull request.
- **Security problems**: don't open an issue; follow [SECURITY.md](SECURITY.md).
- **Fingerprint or TLS handshake problems** often come from the native library, [bogdanfinn/tls-client](https://github.com/bogdanfinn/tls-client). If a profile looks wrong, check whether the same request fails there too.

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Setup

You need Node.js 20 or newer.

```sh
git clone https://github.com/Sahil1337/node-tls-client.git
cd node-tls-client
npm install
```

`npm install` builds `dist/` and `typings/` from `src/`. The native library is downloaded the first time the tests or examples call `initTLS()`.

## Checks

Run these before you open a pull request; CI runs the same ones on Linux and macOS with Node 20, 22 and 24.

```sh
npm run lint          # ESLint
npm run format:check  # Prettier (npm run format fixes it)
npm test              # builds, then runs test/*.test.js
```

CI also runs every file in [`examples/`](examples) against live servers. If you change behavior an example shows, update the example; the docs site's code samples are cut from those files.

## Making changes

- Source is TypeScript in `src/`. Don't edit `dist/` or `typings/` by hand: they are generated.
- Add or update a test in `test/` for any behavior change.
- User-facing changes need a line in [CHANGELOG.md](CHANGELOG.md) under the next version, and a docs update in `website/content/docs/` when they change what users do or see.
- Keep pull requests to one change. Write commit messages in the `type: summary` style the history uses (`fix:`, `feat:`, `docs:`, `test:`, `ci:`).

## Docs site

The documentation at <https://sahil1337.github.io/node-tls-client/> lives in `website/`. Preview it with:

```sh
npm --prefix website install
npm run docs:dev
```

## License

By contributing, you agree that your contributions are licensed under the project's [license](LICENSE).

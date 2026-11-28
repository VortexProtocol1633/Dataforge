# Contributing

Thanks for helping improve DataForge. Bug reports, feature requests and pull
requests are welcome.

## Report an issue

Use the GitHub issue forms when available. For a bug, include the steps to
reproduce it, what you expected, what happened, and your browser/operating
system. Say whether you served `public/` as a static site or ran the optional
Node backend. Do not include real or sensitive table data.

## Set up locally

The static website needs no install or build step. Open `public/index.html`
through a local static server (for example, VS Code Live Server or
`npx serve public`) rather than opening it as a `file://` URL.

To run the optional Node backend:

```bash
npm install
npm start
```

The backend runs at `http://localhost:3210`. To use it with a separate static
server, follow the `df_api` instructions in the README.

## Validate changes

Choose the checks relevant to your change; browser-based checks require a
working Chrome installation:

```bash
npm run audit:case
npm run test:github-pages
npm run test:standalone
npm run test:import
```

Other targeted checks are listed in the README and in `package.json`. Include
the commands you ran and their results in your pull request. If a check needs
an optional dependency or environment setup, mention that rather than
reporting it as passed.

## Pull requests

- Keep changes focused and explain the user-visible result.
- Include reproduction steps for fixes and validation results.
- Update relevant documentation when behavior or setup instructions change.
- Do not commit credentials, runtime data, exports, or private user data.

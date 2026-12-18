# SmallRun for Grok Build

SmallRun runs small server apps that an agent writes, each at its own web
address. Ask Grok Build for an app, and it deploys the app to SmallRun from
its files. SmallRun builds it, keeps its data across restarts, and signs
visitors in, so the app needs no login code.

This plugin adds the SmallRun MCP server, `https://api.smallrun.app/mcp`.
With it the agent can:

- deploy an app and follow its deployment;
- read an app's status and logs, and roll it back;
- list and restore backups;
- start, stop, resize and delete an app;
- make an app public or private, protect it, and invite people to it;
- list an account's apps, limits and app slots.

The plugin has no other parts: no rules, skills, commands or hooks.

## Connect

Install the plugin, then open Settings, MCP, and connect `smallrun`. You
sign in to SmallRun in the browser and approve the connection; a new
account is opened at that step. The connection appears as an access token
in the SmallRun console under Account, where you revoke it.

Grok Build signs in with a fixed client ID,
`https://auth.smallrun.app/clients/grok-build.json`: the client metadata
document SmallRun publishes for Grok Build. Nothing secret is stored in the
plugin.

## Configuration

None. Secret values for your apps, such as API keys, are entered in the
SmallRun console on the app's Secrets page, never through the agent.

## Links

- Documentation: https://www.smallrun.app/docs/agents/
- Support: https://www.smallrun.app/contact/
- Privacy policy: https://www.smallrun.app/privacy/
- Terms of service: https://www.smallrun.app/terms/

## License

The files of this plugin are under the MIT license (see `LICENSE`). The
license does not cover the SmallRun service, which has its own terms, or
the SmallRun name and logo.

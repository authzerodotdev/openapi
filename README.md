<a href="https://authzero.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/authzerodotdev/authzerodotdev/main/logo-light.png"><img src="https://raw.githubusercontent.com/authzerodotdev/authzerodotdev/main/logo-dark.png" alt="AuthZero" width="228"></picture></a>

# AuthZero API descriptions

[OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) descriptions of every HTTP API of [AuthZero](https://authzero.dev). Use them to generate a client, to import the API into your tools, or to check your own code.

[![check](https://github.com/authzerodotdev/openapi/actions/workflows/check.yaml/badge.svg)](https://github.com/authzerodotdev/openapi/actions/workflows/check.yaml)

| File | API | Base address |
|---|---|---|
| [management](openapi/management.yaml) | Applications, users, clients, access, and everything else in the console | `https://console.authzero.dev/api/v1` |
| [authzen](openapi/authzen.yaml) | Ask whether somebody may do something ([guide](https://developers.authzero.dev/authzen)) | your application |
| [tenants](openapi/tenants.yaml) | An admin page for your business customers ([guide](https://developers.authzero.dev/tenants-api)) | your application |
| [sign-in](openapi/sign-in.yaml) | Your own sign-in page ([guide](https://developers.authzero.dev/own-sign-in-page)) | your application |
| [sign-in-step](openapi/sign-in-step.yaml) | Your own step in sign-in ([guide](https://developers.authzero.dev/own-step)) | your service |
| [scim](openapi/scim.yaml) | Users from a company's directory ([guide](https://developers.authzero.dev/user-sync)) | your application |
| [signals](openapi/signals.yaml) | Security events from a company's identity provider ([guide](https://developers.authzero.dev/security-signals)) | your application |
| [signal-streams](openapi/signal-streams.yaml) | Security events for your applications ([guide](https://developers.authzero.dev/signal-streams)) | your application |
| [vault](openapi/vault.yaml) | Secrets of your customers ([guide](https://developers.authzero.dev/vault)) | your application |
| [connected-accounts](openapi/connected-accounts.yaml) | Accounts that people connected at other services | your application |
| [relay](openapi/relay.yaml) | Calls with a key that the caller never sees ([guide](https://developers.authzero.dev/relay)) | your application |
| [mcp-events](openapi/mcp-events.yaml) | Webhooks of your system that become events for agents ([guide](https://developers.authzero.dev/relay/mcp-events)) | your application |
| [clearance](openapi/clearance.yaml) | Requests of agents that wait for a person ([guide](https://developers.authzero.dev/clearance)) | your application |
| [sandboxes](openapi/sandboxes.yaml) | Programs that sign in with the token of their platform ([guide](https://developers.authzero.dev/sandboxes)) | your application |

Your application is at `https://YOUR-APPLICATION.authzero.dev`. OAuth 2.0 and OpenID Connect have standard metadata instead: `https://YOUR-APPLICATION.authzero.dev/.well-known/openid-configuration`.

## Generate a client

TypeScript types with [openapi-typescript](https://openapi-ts.dev):

```bash
npx openapi-typescript https://raw.githubusercontent.com/authzerodotdev/openapi/main/openapi/management.yaml --output authzero.d.ts
```

Any other generator that knows OpenAPI 3.1 works too.

## Where the files come from

AuthZero is written from these descriptions: a change starts here, and the tests compare them with what the server serves. The [reference](https://developers.authzero.dev/reference) is made of the same files. Each release of AuthZero writes them here, with a tag of the same version.

So please don't send changes to these files. If something is wrong or missing, [open an issue](https://github.com/authzerodotdev/openapi/issues) or write to [isroil@authzero.dev](mailto:isroil@authzero.dev).

The license of the descriptions is [Apache 2.0](LICENSE).

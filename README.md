# Groundhog clients

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/svg/lockups/lockup-tagline-dark.svg">
  <img src="assets/brand/svg/lockups/lockup-tagline-light.svg" alt="Groundhog: HTTPS tunnels for local development" width="400">
</picture>

Groundhog gives local applications a public HTTPS address through the hosted Groundhog service at
[groundhog.unifinity.com](https://groundhog.unifinity.com).
This repository owns the MIT-licensed developer clients: the Aspire integration, CLI, Agent and Protocol.

## Aspire

The setup below uses **2.0.0**.

Before running a client, [sign in to Groundhog](https://groundhog.unifinity.com) and create your free workspace.
Follow [Create your free workspace](https://groundhog.unifinity.com/docs/workspace), then
[Create a tunnel](https://groundhog.unifinity.com/docs/create-tunnel). Keep the tunnel's name and one-time connection
key private while you configure your app. Your workspace address is a dashboard path, not your tunnel name.

Requires .NET 10, Aspire 17.0.1 or later and the Aspire.Hosting.Dotnet package for project registration.
If you use Aspire 13.6, follow the [Groundhog 1.3.2 guide](https://github.com/Unifinity-Software/groundhog-client/blob/agent-v1.3.2/docs/aspire.md).
In your AppHost directory:

```text
dotnet add package Groundhog.Aspire.Hosting --version 2.0.0
```

```csharp
builder.AddDotnetProject("web", "../Web/Web.csproj").WithGroundhogTunnel("my-tunnel");
```

`my-tunnel` is the tunnel name you created. This adds a `web-tunnel` resource and a secret parameter,
`groundhog-my-tunnel-key`. Enter the connection key when the Aspire dashboard asks for it, or set
`Parameters:groundhog-my-tunnel-key` in the AppHost's user secrets. Turn on **Save to user secrets** in the prompt if you
want Aspire to remember it on this computer; user secrets are outside the repository and are not encrypted.
To pass the public address to your app:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj");
web.WithGroundhogTunnel("my-tunnel", configure: tunnel =>
    web.WithEnvironment("PublicOrigin", tunnel.Resource.PublicAddress));
```

See the [package-only quickstart](samples/AspireQuickstart/README.md) and [Aspire guide](docs/aspire.md).
Install using `dotnet add package`: current Aspire CLI integration search filters package prefixes and
does not discover this package.

## CLI

```text
dotnet tool install --global Groundhog.Cli --version 2.0.0
groundhog host my-tunnel --port 5173
```

Run `groundhog` for a full-screen terminal app: a menu with live previews, tunnel and local-agent dashboards, in-frame
actions and a live hosting view. Scripts use commands such as `login`, `list` and `describe`, whose output is unchanged.
The app, live hosting, local status, request queries, statistics and background agents are documented in the
[CLI guide](docs/cli.md).

![The Groundhog CLI home dashboard](docs/images/cli-home.png)
Remote management signs in to the service through its CLI authorization API. Supply an existing tunnel's connection key through `GROUNDHOG_KEY`.
Use the same [workspace](https://groundhog.unifinity.com/docs/workspace) and
[tunnel setup](https://groundhog.unifinity.com/docs/create-tunnel) before starting the CLI. Aspire and the CLI connect to the hosted
service automatically.

## Documentation

Start with the [client handbook](docs/README.md) for client selection and an end-to-end verification checklist.
Use [troubleshooting](docs/troubleshooting.md) for key changes, HTTPS, reconnecting and public-host errors.

CLI **2.0.0** supports the [VS Code preview](ide/vscode/README.md),
[Visual Studio preview](ide/visualstudio/README.md) and [local MCP server](docs/mcp.md) for AI assistants.
Follow each extension's guide for package availability and supported-host qualification; these are separate from
the CLI package release. Share a tunnel's settings through [groundhog.json](docs/cli.md#project-configuration).
The MCP server uses the CLI's sign-in and starts read-only over local stdio; actions require opt-in and confirmation.

## Development

```text
dotnet build Groundhog.Client.slnx -c Release
dotnet test --solution Groundhog.Client.slnx -c Release --no-build
dotnet pack Groundhog.Client.slnx -c Release --no-build -o artifacts/packages
```

Tests use local fake relays and temporary credentials. No private checkout or production account is required.
See [contributing](CONTRIBUTING.md), [security reporting](SECURITY.md), and [releasing](docs/client-release.md).

Published by:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/unifinity-lockup-dark.svg">
  <img src="assets/brand/unifinity-lockup-light.svg" alt="Unifinity" width="160">
</picture>

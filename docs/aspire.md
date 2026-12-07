# Groundhog in a .NET Aspire AppHost

`Groundhog.Aspire.Hosting` adds a tunnel to a .NET Aspire AppHost. The tunnel gives one of your app's endpoints a
public HTTPS address through the hosted Groundhog service, and other resources can use that address in their settings (a
public-origin setting, a webhook base address, a dev server's allowed hosts).

The agent runs inside the AppHost process through the `Groundhog.Agent` library, so there's no tool to install and no
extra process. The connection key is a secret parameter: it's handed to the agent in memory and never appears on a
command line, in the dashboard or in a log.

Create a tunnel in the Groundhog website and keep its connection key. The service address is automatic.
See the [illustrated walkthrough](../samples/AspireQuickstart/README.md) for first-time setup and validation.
See [agent.md](agent.md) for what the agent does
once it's connected (reconnecting, what your app sees).

## Install

This guide uses **2.0.0**.

Add the `Groundhog.Aspire.Hosting` package to the AppHost project from nuget.org:

```
dotnet add package Groundhog.Aspire.Hosting --version 2.0.0
```

Groundhog.Aspire.Hosting 2.0.0 needs Aspire 17.0.1 or later and .NET 10. If your AppHost uses Aspire 13.6,
use Groundhog.Aspire.Hosting 1.3.2 and the [1.3.2 guide](https://github.com/Unifinity-Software/groundhog-client/blob/agent-v1.3.2/docs/aspire.md).
For the project registrations shown here, add `Aspire.Hosting.Dotnet` to your AppHost at the same version as your other Aspire packages. The complete runnable package consumer is
[samples/AspireQuickstart](../samples/AspireQuickstart/README.md). Earlier previews were built before this
public repository existed; releases from this repository include public source links. The NuGet README
contains the essential setup.

You can optionally check `GET https://groundhog.unifinity.com/_groundhog/v1/health`. A compatible response includes
`"status":"ok"` and protocol `1`; another protocol version requires a client update.
The sample includes `check-relay.ps1` for this optional preflight. The agent still handles a refused protocol
with a permanent failure; the integration does not add a startup dependency on the health endpoint.

## Add a tunnel

In the AppHost, add a tunnel to the resource you want to share:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

builder.AddDotnetProject("web", "../Web/Web.csproj").WithGroundhogTunnel("my-tunnel");

builder.Build().Run();
```

`WithGroundhogTunnel(tunnelName)` connects to the hosted Groundhog service. `tunnelName` is the name created on the
website, without a URL or domain. It adds:

- a tunnel resource named `<resource name>-tunnel` (`web-tunnel` above), shown in the dashboard;
- a secret parameter named `groundhog-<tunnel name>-key` (`groundhog-my-tunnel-key` above) for the connection key.

Enter the key when the Aspire dashboard asks for the unresolved parameter, and enable **Save to user secrets** to
remember it on this computer. Or store `Parameters:groundhog-my-tunnel-key` in the AppHost's **Manage User Secrets**
editor. Keep the key out of `appsettings.json`, source control and shell history. If you declare a secret parameter
with that name yourself (for example to add a description), it's reused.

The tunnel forwards to the resource's `https` endpoint, or to its `http` endpoint if it has no `https` one. Pass
`endpointName` to choose another, for example `WithGroundhogTunnel("my-tunnel", endpointName: "http")`. Building the
AppHost fails with a message naming the resource if it has no such endpoint. An HTTPS endpoint needs a certificate
this machine trusts (`dotnet dev-certs https --trust` for ASP.NET Core development certificates). TLS uses the
endpoint hostname while your app receives the public `Host`. The tunnel starts once the endpoint has its port.

Use `configure` to work with the tunnel, for example to give your app its public address or to turn on request
logging:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

web.WithGroundhogTunnel("my-tunnel", configure: tunnel =>
{
    tunnel.WithRequestLogging();
    web.WithEnvironment("PublicOrigin", tunnel.Resource.PublicAddress)
       .WithEnvironment("Webhooks__BaseUrl", ReferenceExpression.Create($"{tunnel.Resource.PublicAddress}/webhooks"));
});
```

### Explicit form

`AddGroundhogTunnel` adds the same tunnel when you want to choose the resource name or the key parameter yourself,
or take the tunnel name from a parameter:

```csharp
// tunnelKey holds my-tunnel's connection key. secret: true makes it a secret parameter:
// Aspire masks it in the dashboard and reads it from Parameters:groundhog-tunnel-key in user secrets.
var tunnelKey = builder.AddParameter("groundhog-tunnel-key", secret: true);

var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

var webTunnel = builder.AddGroundhogTunnel("web-tunnel", "my-tunnel", tunnelKey)
    .WithReference(web.GetEndpoint("https"));

web.WithEnvironment("PublicOrigin", webTunnel.Resource.PublicAddress);
```

`AddGroundhogTunnel(name, tunnelName, key)` takes three values:

| Parameter | In this example | What it is | Where it comes from |
| --- | --- | --- | --- |
| `name` | `"web-tunnel"` | The tunnel's resource name in the AppHost. It's the row in the Aspire dashboard; Groundhog never sees it. | You choose it. |
| `tunnelName` | `"my-tunnel"` | The tunnel's name in Groundhog. It becomes the public host, `my-tunnel.groundhog.unifinity.com`. | The name you gave the tunnel when you created it in the Groundhog dashboard. It can also be a parameter. |
| `key` | `tunnelKey` | The tunnel's connection key, as a secret parameter (`secret: true`). Anything else is refused when the AppHost is built. | **Copy key** when you create the tunnel in the Groundhog dashboard. |

`.WithReference(endpoint)` sets where requests go. HTTP and HTTPS endpoints work.

`webTunnel.Resource.PublicAddress` is `https://my-tunnel.groundhog.unifinity.com`, so `web` gets that value as
`PublicOrigin`.

![A visitor reaches web through the Groundhog service and the web-tunnel resource, which also gives web its public address as PublicOrigin](images/aspire-web-tunnel.svg)

The hosted service address is defined once in `GroundhogService.DefaultRelayAddress` and shared with the CLI. A future
address change is delivered in a client update.

### One tunnel per developer

A tunnel serves one computer at a time, so on a team each developer creates their own tunnel, for example
`my-tunnel-dev1` and `my-tunnel-dev2`. `WithGroundhogTunnel()` without a tunnel name reads the tunnel's name and key
from each developer's user secrets instead of the AppHost code, so the code is the same for everyone and nobody's
tunnel name is committed. Each developer saves their own 2 values first.

The quickest way to save them is the [Groundhog CLI](cli.md#put-a-tunnel-in-an-aspire-apphosts-user-secrets): signed
in with `groundhog login`, create the tunnel with `--project` set to the AppHost's project file:

```sh
groundhog create my-tunnel-dev1 --project AppHost/AppHost.csproj
```

The CLI sets `Parameters:groundhog-tunnel-name` to `my-tunnel-dev1` and `Parameters:groundhog-tunnel-key` to the new
tunnel's connection key in the AppHost's user secrets, without printing the key. For a tunnel created earlier from
the CLI on this computer, `key copy` writes the same 2 values from the key the CLI saved then:

```sh
groundhog key copy my-tunnel-dev1 --project AppHost/AppHost.csproj
```

A tunnel created in the Groundhog dashboard or on another computer has no saved key here.
`groundhog key rotate my-tunnel-dev1 --project AppHost/AppHost.csproj` makes a new key and writes both values; anything
still using the old key disconnects. To replace a key that other computers or deployments still use without
disconnecting them, run `groundhog key add my-tunnel-dev1 --project AppHost/AppHost.csproj` instead: the old key keeps
working until you revoke it (see [Rotate a connection key without downtime](cli.md#rotate-a-connection-key-without-downtime)).

Or save them with `dotnet user-secrets`, from the AppHost project folder. In PowerShell, the key is read at a hidden
prompt so it stays out of shell history:

```powershell
dotnet user-secrets set "Parameters:groundhog-tunnel-name" "my-tunnel-dev1"
$tunnelKey = Read-Host "Groundhog connection key" -MaskInput
dotnet user-secrets set "Parameters:groundhog-tunnel-key" $tunnelKey
Remove-Variable tunnelKey
```

In the AppHost, add the tunnel without a name:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj").WithGroundhogTunnel();
```

`WithGroundhogTunnel()` adds:

- a tunnel resource named `web-tunnel`, as `WithGroundhogTunnel("my-tunnel")` does;
- a parameter named `groundhog-tunnel-name`, read from `Parameters:groundhog-tunnel-name`;
- a secret parameter named `groundhog-tunnel-key`, read from `Parameters:groundhog-tunnel-key`.

It forwards to the same endpoint as `WithGroundhogTunnel("my-tunnel")` would. Pass `endpointName` by name, for
example `WithGroundhogTunnel(endpointName: "http")`: a string in the first position is a tunnel name. If you declare
parameters with these 2 names yourself (for example to add a description), they're reused; the key parameter must be
secret.

To give `web` its public address as well, pass `configure`:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

web.WithGroundhogTunnel(configure: webTunnel =>
    web.WithEnvironment("PublicOrigin", webTunnel.Resource.PublicAddress));
```

On the computer of the developer who saved `my-tunnel-dev1`, the tunnel connects as `my-tunnel-dev1`,
`webTunnel.Resource.PublicAddress` is `https://my-tunnel-dev1.groundhog.unifinity.com`, and `web` gets that value as
`PublicOrigin`. On the computer of the developer who saved `my-tunnel-dev2`, the same code gives
`https://my-tunnel-dev2.groundhog.unifinity.com`.

![Each developer's AppHost reads its own tunnel name and key from user secrets, so each web-tunnel has its own public address](images/aspire-team.svg)

Instead of saving the values with the CLI or `dotnet user-secrets`, a developer can leave them unset and enter both
when the Aspire dashboard asks, with **Save to user secrets** on. Keep both out of committed settings files: a shared tunnel
name makes every developer take the same tunnel over from each other.

To use other parameter names, declare the parameters and pass them to `AddGroundhogTunnel`. The CLI writes them with
`--name-parameter web-tunnel-name --key-parameter web-tunnel-key`:

```csharp
// tunnelName holds the developer's tunnel name, read from Parameters:web-tunnel-name.
var tunnelName = builder.AddParameter("web-tunnel-name");
// tunnelKey holds that tunnel's connection key, read from Parameters:web-tunnel-key.
// secret: true makes it a secret parameter, which Aspire masks in the dashboard.
var tunnelKey = builder.AddParameter("web-tunnel-key", secret: true);

var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

var webTunnel = builder.AddGroundhogTunnel("web-tunnel", tunnelName, tunnelKey)
    .WithReference(web.GetEndpoint("https"));
```

On the same developer's computer, `tunnelName` is `my-tunnel-dev1` and `webTunnel.Resource.PublicAddress` is
`https://my-tunnel-dev1.groundhog.unifinity.com`.

### Service discovery through the tunnel

When a gateway (for example YARP) proxies to internal services and only the gateway has a tunnel, the internal
services can get the gateway's public address through service discovery with `WithReference(target, tunnel)`, the
same shape as Aspire's dev tunnels. Here `api-gateway` sits in front of `service-a` and
`service-b`, and the tunnel is named `my-tunnel`:

```csharp
// tunnelKey holds my-tunnel's connection key. secret: true makes it a secret parameter:
// Aspire masks it in the dashboard and reads it from Parameters:groundhog-tunnel-key in user secrets.
var tunnelKey = builder.AddParameter("groundhog-tunnel-key", secret: true);

var serviceA = builder.AddDotnetProject("service-a", "../ServiceA/ServiceA.csproj");
var serviceB = builder.AddDotnetProject("service-b", "../ServiceB/ServiceB.csproj");

var apiGateway = builder.AddDotnetProject("api-gateway", "../ApiGateway/ApiGateway.csproj")
    .WithReference(serviceA)
    .WithReference(serviceB);

var apiGatewayTunnel = builder.AddGroundhogTunnel("api-gateway-tunnel", "my-tunnel", tunnelKey)
    .WithReference(apiGateway.GetEndpoint("https"));

serviceA.WithReference(apiGateway, apiGatewayTunnel);
serviceB.WithReference(apiGateway, apiGatewayTunnel);
```

`service-a` and `service-b` each get `services__api-gateway__https__0=https://my-tunnel.groundhog.unifinity.com`, so
`https://api-gateway` and `https+http://api-gateway` resolve to the public address. Only an `https` entry is set: the
public address is always HTTPS. The value is resolved when each service starts, as described below, and neither
waits for the tunnel. The tunnel must forward to the referenced resource; another target is refused when the AppHost
is built. In publish mode nothing is set. Calls through the public address pass the tunnel's visitor access rules.

![A webhook sender reaches api-gateway through the Groundhog service and api-gateway-tunnel; service-a and service-b get api-gateway's public address](images/aspire-gateway.svg)

With `WithGroundhogTunnel`, get the tunnel it added with `GetGroundhogTunnel()`:

```csharp
var apiGateway = builder.AddDotnetProject("api-gateway", "../ApiGateway/ApiGateway.csproj")
    .WithReference(serviceA)
    .WithReference(serviceB)
    .WithGroundhogTunnel("my-tunnel");

var apiGatewayTunnel = apiGateway.GetGroundhogTunnel();

serviceA.WithReference(apiGateway, apiGatewayTunnel);
serviceB.WithReference(apiGateway, apiGatewayTunnel);
```

`GetGroundhogTunnel()` fails if no tunnel, or more than one, forwards to the resource.

## Visitor access rules

By default anyone with the address can reach a tunnel. Declare who may visit, per path, as part of the AppHost:

```csharp
builder.AddDotnetProject("web", "../Web/Web.csproj")
    .WithGroundhogTunnel("my-tunnel", access => access
        .Allow(VisitorAllow.Members)
        .Path("/webhooks", VisitorAllow.Anyone)
        .Path("/api", VisitorAllow.ApiKeys, VisitorAllow.Ips)
        .IpRange("203.0.113.0/24")
        .ApiKey(builder.AddParameter("my-tunnel-api-key", secret: true)));
```

- `Allow(...)` is the default rule for paths no `Path` rule matches; without it, anyone may visit. A request passes
  when any listed method passes.
- `VisitorAllow.Anyone` (on its own), `Members` (members of the tunnel's workspace, after signing in to Groundhog in
  the browser), `ApiKeys` (one of the tunnel's API keys in the `X-Groundhog-Api-Key` header) and `Ips` (an address in
  an `IpRange`).
- `Path(prefix, ...)`: the longest matching prefix wins, on segment boundaries and ignoring case. Keep webhook and
  OAuth callback paths on `Anyone`: those senders can't sign in.
- `ApiKey(parameter)` takes a secret parameter holding an API key, for example one printed by
  `groundhog api-key create my-tunnel <label>`, set in user secrets like the connection key. API keys are what callers
  send; the connection key is the agent's own credential. Only the API key's SHA-256 hash is sent.
- The rules are checked when the AppHost is built, with the service's own validation (limits: 32 paths, 64 IP
  ranges, 10 API keys). The tunnel's dashboard properties show them, without API keys.
- With the explicit form, use `tunnel.WithVisitorAccess(access => ...)`. The `access` overload of
  `WithGroundhogTunnel` also takes `endpointName` and `configure`.
- The agent sends the rules on every connection and they replace the tunnel's stored rules. If the tunnel's visitor
  access is managed in the Groundhog dashboard, or the service refuses the rules, the tunnel fails with the
  service's reason; a service without visitor access support fails it too, so the app is never exposed without its
  rules. Without `access`, the tunnel's stored rules are left alone.

## Use the public address

`tunnel` is the tunnel builder passed to `configure` (or returned by `AddGroundhogTunnel`).

| Value | Example | Use it for |
| --- | --- | --- |
| `tunnel.Resource.PublicAddress` | `https://my-tunnel.groundhog.unifinity.com` | Public-origin settings, OAuth redirect bases, webhook URLs |
| `tunnel.Resource.PublicHost` | `my-tunnel.groundhog.unifinity.com` | A dev server's allowed hosts |

Pass either to `WithEnvironment`, or use it inside `ReferenceExpression.Create($"...")` to build a longer address.
`PublicAddress` is an origin: no path and no trailing slash.

For a Vite dev server, which refuses host names it doesn't know:

```csharp
var frontend = builder.AddViteApp("frontend", "../frontend");
frontend.WithGroundhogTunnel("my-tunnel", configure: tunnel =>
    frontend.WithEnvironment("VITE_ALLOWED_HOST", tunnel.Resource.PublicHost));
```

```ts
// vite.config.ts
server: { allowedHosts: process.env.VITE_ALLOWED_HOST ? [process.env.VITE_ALLOWED_HOST] : [] }
```

### Where the value comes from

The address is the one the relay announces when the agent connects. A resource that uses it waits for the tunnel's
first connection attempt, for at most 5 seconds. If that attempt fails or takes longer, the resource gets the address
the tunnel normally has, `https://<tunnel name>.<service host>` (for example `https://my-tunnel.groundhog.unifinity.com`),
and starts anyway.

## It never holds up your app

Using the address doesn't make a resource wait for the tunnel to connect. If the relay is down, the key is wrong or
you're offline, the tunnel shows the problem in the dashboard and everything else starts and runs locally as usual.

If a resource really can't start without the tunnel, say so explicitly:

```csharp
var webhookWorker = builder.AddDotnetProject("webhook-worker", "../WebhookWorker/WebhookWorker.csproj");
web.WithGroundhogTunnel("my-tunnel", configure: tunnel => webhookWorker.WaitFor(tunnel));
```

`WaitFor` waits until the tunnel is connected, and fails the waiting resource if the tunnel stops for good (for
example because the relay rejected the key).

## In the dashboard

A tunnel shows with a paw print icon (Fluent UI `AnimalPawPrint`). The Aspire dashboard can only draw Fluent UI icons,
which have no groundhog. To choose another Fluent UI icon, call `WithIconName` on the tunnel builder, for example
`webTunnel.WithIconName("PlugConnected")`.

| State | Meaning |
| --- | --- |
| Starting | Waiting for the target endpoint's port, or for a parameter that has no value yet. |
| Connecting | Making the first connection to the relay. |
| Running | Connected. The public address is shown as the resource's URL. |
| Reconnecting | The connection dropped (sleep, network change, relay restart). The agent retries by itself: 1, 2, 4, 8, 16, then every 30 seconds. |
| Failed to start | The tunnel stopped without ever connecting: a bad setting, a rejected key, an unknown tunnel. The reason is in its console log. |
| Exited | The tunnel was connected but stopped for good, for example because the key was regenerated or another agent took the tunnel over. |
| Stopping | The tunnel's **Stop** or **Restart** command is stopping its agent. |
| Finished | The tunnel was stopped by its **Stop** command or by the AppHost shutting down. |

The tunnel's console log has one line per connection change, for example
`Connected: https://my-tunnel.groundhog.unifinity.com/ → http://localhost:5173/`, and the reason whenever it disconnects or
stops. Its details show the relay, the tunnel name and where requests go; the key is never shown.

### Dashboard commands

Aspire adds Start, Stop and Restart to executables, containers and projects itself. A tunnel's agent runs inside the
AppHost process instead, so the package adds the same commands to the tunnel. They use Aspire's own command names
(`resource-start`, `resource-stop`, `resource-restart`), so the dashboard places them where it places the built-in
ones.

| Command | Available when | What it does |
| --- | --- | --- |
| Start | Not started, Finished, Exited or Failed to start | Starts a new agent. It reads the relay, tunnel name, key and target endpoint again, so a key or endpoint that changed since the last run is used. |
| Stop | Starting, Connecting, Running or Reconnecting | Stops this tunnel's agent. The state goes to Stopping, then Finished. The AppHost and other tunnels keep running. |
| Restart | Starting, Connecting, Running or Reconnecting | Stops the agent, then starts a new one with the current settings: Stopping, Finished, Starting, Connecting, Running. |
| Test public address | Running | Sends a GET to the public address, as a visitor would, and shows the status and response time, for example `GET https://my-tunnel.groundhog.unifinity.com/ returned 200 OK in 142 ms.` The same line goes to the tunnel's console log. A 5xx status, an error or no response within 10 seconds is reported as a failure. |
| Log requests | Request logging is off | Turns on [request logging](#request-logging) without restarting the tunnel. |
| Stop logging requests | Request logging is on | Turns request logging off. |

Start and Stop show one at a time, like Aspire's built-in commands. Only one command runs per tunnel at a time, so two
clicks cannot start overlapping agents. Environment variables already resolved for other resources keep the values
they had when those resources started.

A resource that waits for the tunnel with `WaitFor` waits until the tunnel is Running. Stopping the tunnel later
doesn't stop that resource.

### Start a tunnel only when you need it

By default a tunnel starts with the AppHost. To keep `my-tunnel` stopped until you click **Start** in the dashboard,
add Aspire's `WithExplicitStart()` to the tunnel builder:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

web.WithGroundhogTunnel("my-tunnel", configure: tunnel => tunnel.WithExplicitStart());
```

The tunnel shows as Not started until you start it. A resource that waits for it with `WaitFor` waits until then.
Resources that use `tunnel.Resource.PublicAddress` still start: after a few seconds without a connection, the address
is `https://my-tunnel.groundhog.unifinity.com`.

### Request logging

Opt in with `.WithRequestLogging()` on the tunnel builder to add one console line per completed request:

```text
GET /api/health 200 12 ms
WS /socket 101 850 ms
```

Logging is off by default. The tunnel's **Log requests** and **Stop logging requests** dashboard commands switch it on
and off while the AppHost runs; the tunnel's **Request logging** detail shows which is in effect. Lines contain the method (`WS` for WebSockets), path, status and duration in milliseconds;
query strings, headers and bodies are omitted. WebSocket duration covers the full connection and is logged when it
closes. The `Connected:` line includes the public URL for opening the live app; individual lines describe completed
traffic and do not link to stored request details.

### CLI and IDE discovery

Running tunnels register a named pipe restricted to the current OS user. `groundhog ps` labels them as Aspire;
`groundhog status my-tunnel` and `groundhog requests my-tunnel` show their connection and recent request metadata.
The local registration contains no connection keys, headers or bodies, and request query strings are omitted.
`groundhog stop my-tunnel` refuses to stop an Aspire tunnel and names its AppHost process. Stop or restart the tunnel
from Aspire instead. Library hosts can disable local discovery with `GroundhogAgentOptions.RegisterLocalSession = false`.

## Deploying

A tunnel is for local development. In publish mode the agent never starts, and the deployment manifest leaves out the
tunnel, the parameters `WithGroundhogTunnel` adds, and every environment variable whose value uses the tunnel's
`PublicAddress` or `PublicHost`. A deployed app has its own public address, so give it that through the deployment's
own configuration. The same AppHost code works for both:

```csharp
var web = builder.AddDotnetProject("web", "../Web/Web.csproj");

web.WithGroundhogTunnel("my-tunnel", configure: tunnel =>
    web.WithEnvironment("PublicOrigin", tunnel.Resource.PublicAddress)
       .WithEnvironment("Webhooks__BaseUrl", ReferenceExpression.Create($"{tunnel.Resource.PublicAddress}/webhooks")));
```

When the AppHost runs locally, `web` gets `PublicOrigin` set to `https://my-tunnel.groundhog.unifinity.com` and
`Webhooks__BaseUrl` set to `https://my-tunnel.groundhog.unifinity.com/webhooks`. In the published manifest, `web` has
neither variable. Without this, each would be an expression such as `{web-tunnel.outputs.publicAddress}` that refers to
a resource the deployment doesn't have.

Only environment variables are left out. A command-line argument that uses the address (with `WithArgs`) is published
as such an expression, so add it only when `builder.ExecutionContext.IsRunMode` is `true`.

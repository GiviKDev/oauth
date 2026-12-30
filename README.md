# GiviKDev.OAuth

[![CI](https://github.com/GiviKDev/oauth/actions/workflows/ci.yml/badge.svg)](https://github.com/GiviKDev/oauth/actions/workflows/ci.yml)
[![NuGet](https://img.shields.io/nuget/v/GiviKDev.OAuth)](https://www.nuget.org/packages/GiviKDev.OAuth)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

OAuth 2.1 facade for ASP.NET Core. Bridges MCP servers with
enterprise identity providers that do not support compatible
registration or resource-indicator behaviour.

The facade serves authorization server metadata (RFC 8414), redirects
authorization requests, and forwards token exchanges to the upstream
identity provider. Its registration endpoint returns a preconfigured
client identifier. No new registration is created.

## Design

The project separates the protocol facade from identity-provider
configuration and MCP integration. Applications can use the core
package alone or compose it with the Entra and MCP adapters.

- **Identity provider:** authenticates users and issues tokens.
- **Facade:** adapts discovery and OAuth protocol requests.
- **Resource server:** validates tokens and authorizes access.

The default handlers leave token issuance, validation, credential
storage and login sessions to the host and its upstream provider. See [scope](docs/003-scope.md) and
[architecture](docs/005-architecture.md) for the intended boundary.
Provider-specific compatibility should be verified for the chosen
client and identity provider.

## Quick Start

```csharp
builder.Services.AddOAuth(opts =>
{
    opts.UpstreamAuthorizeEndpoint = "https://idp.example.com/authorize";
    opts.UpstreamTokenEndpoint = "https://idp.example.com/token";
    opts.ClientId = "my-client-id";
    opts.ScopesSupported = ["openid", "profile"];
});

app.MapOAuth();
```

### With Microsoft Entra ID

```csharp
builder.Services.AddOAuthEntra(opts =>
{
    opts.TenantId = "your-tenant-id";
    opts.ClientId = "your-client-id";
    opts.ScopesSupported = ["openid", "profile"];
});

app.MapOAuth();
```

### With MCP Server

```csharp
builder.Services.AddOAuth(opts =>
{
    opts.UpstreamAuthorizeEndpoint = "https://idp.example.com/authorize";
    opts.UpstreamTokenEndpoint = "https://idp.example.com/token";
    opts.ClientId = "my-client-id";
    opts.ScopesSupported = ["openid", "profile"];
});

builder.Services.AddOAuthMcp();

builder.Services.AddMcpServer()
    .WithHttpTransport();

app.UseAuthentication();
app.UseAuthorization();
app.MapOAuth();
app.MapMcp().RequireAuthorization();
```

### With Entra + MCP (composable)

```csharp
builder.Services.AddOAuthEntra(opts =>
{
    opts.TenantId = "your-tenant-id";
    opts.ClientId = "your-client-id";
    opts.ScopesSupported = ["api://your-api/access_as_user"];
});

builder.Services.AddOAuthMcp();

builder.Services.AddMcpServer()
    .WithHttpTransport();

app.UseAuthentication();
app.UseAuthorization();
app.MapOAuth();
app.MapMcp().RequireAuthorization();
```

## What It Does

| Endpoint | Behaviour |
|---|---|
| `/.well-known/oauth-authorization-server` | Serves AS metadata with local URLs |
| `/.well-known/oauth-protected-resource` | Serves PRM with scopes and AS URLs (MCP package) |
| `/authorize` | Redirects to upstream IdP |
| `/token` | Proxies POST to upstream token endpoint |
| `/register` | Returns pre-registered client_id (DCR facade) |

## Packages

| Package | Purpose |
|---|---|
| [`GiviKDev.OAuth`](https://www.nuget.org/packages/GiviKDev.OAuth) | Core facade - AS metadata, /authorize proxy, /token proxy, DCR facade |
| [`GiviKDev.OAuth.Mcp`](https://www.nuget.org/packages/GiviKDev.OAuth.Mcp) | MCP integration - Protected Resource Metadata via the MCP SDK |
| [`GiviKDev.OAuth.Entra`](https://www.nuget.org/packages/GiviKDev.OAuth.Entra) | Entra adapter - computes upstream URLs, strips `resource` parameter |

## Documentation and verification

- [Problem and context](docs/001-problem.md)
- [Scope and explicit exclusions](docs/003-scope.md)
- [Package architecture and request flows](docs/005-architecture.md)
- [Protocol findings](docs/007-protocol-findings.md)
- [Roadmap](docs/006-roadmap.md)
- [Test projects](tests/)
- [Security policy](SECURITY.md)

All three packages target .NET 10 and .NET 11. Use the .NET 11 SDK
and install the ASP.NET Core 10 runtime to test both targets.
Run these commands from the repository root.

```bash
make dotnet-build
make dotnet-test
```

The security policy describes how to report vulnerabilities privately.
Read the scope and protocol findings before deploying the facade for
a particular identity provider.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

# Jellyfin TMDB Proxy Plugin

Routes requests to these four hosts through a configurable HTTP,
HTTPS, or SOCKS5 proxy (with optional username/password auth):

- `api.tmdb.org`
- `image.tmdb.org`
- `images.tmdb.org`
- `api.themoviedb.org`

All other outbound traffic from Jellyfin is unaffected.

## How it works

The plugin sets .NET's process-wide `HttpClient.DefaultProxy` to a
custom `IWebProxy` (`TmdbSelectiveProxy`) at startup. That proxy's
`IsBypassed()` check returns `true` (i.e. "don't proxy this") for
every host except the four listed above, so only TMDB traffic is
ever actually routed through your configured proxy.

`HttpClient.DefaultProxy` is honored by any `HttpClient` /
`SocketsHttpHandler` that doesn't explicitly set its own `Proxy` or
`UseProxy = false`. Jellyfin's built-in TMDB metadata/image-fetching
code, as of the versions this was written against, creates its
HttpClients without overriding proxy settings, so this should
actually intercept it — unlike a named-`HttpClient`-based approach,
which the built-in provider never resolves.


## SOCKS5 auth

.NET's built-in SOCKS4/4a/5 client support reads username/password
from the proxy URI's userinfo (`socks5://user:pass@host:port`), which
is how this plugin passes SOCKS5 credentials through.

## HTTP/HTTPS proxy auth

For HTTP/HTTPS proxy types, credentials are set via
`IWebProxy.Credentials` (`NetworkCredential`), which .NET uses for
Basic/Digest proxy auth challenges.

## Build

Targets Jellyfin 12.4 / .NET 10. Requires the .NET 10 SDK.

```bash
dotnet build -c Release
```

`Jellyfin.Controller`/`Jellyfin.Model` are pinned to `12.4.0` in the
`.csproj`; `targetAbi` in `manifest.json` is `12.4.0.0`.

## Install

### Via plugin repository (recommended)

1. Open **Dashboard → Plugins → Repositories**.
2. Add this repository URL:
   `https://raw.githubusercontent.com/dmdymov/Jellyfin.Plugin.TmdbProxy/main/manifest.json`
3. Open the **Catalog** tab, find **TMDB Proxy** and install version `1.1.0.0` (Jellyfin 12.4+).
4. Restart Jellyfin if prompted.

The plugin package is published at
`https://github.com/dmdymov/Jellyfin.Plugin.TmdbProxy/releases`.

### Manually

Copy `Jellyfin.Plugin.TmdbProxy.dll` from `bin/Release/net10.0/` into
`<plugins dir>/TmdbProxy_1.1.0.0/` (`%ProgramData%\Jellyfin\Server\plugins`
for tray installs on Windows, `/var/lib/jellyfin/plugins/` on Linux),
then restart Jellyfin.

Configure proxy type, host, port, and optional credentials under
**Dashboard → Plugins → TMDB Proxy**.

## Security note

The proxy password is stored in the plugin's config XML on disk in
plain text (standard for Jellyfin plugin configs, not specific to
this one) — use a dedicated proxy credential, not one reused
elsewhere.

## Files

- `Plugin.cs` — sets `HttpClient.DefaultProxy` at startup and on config changes
- `TmdbSelectiveProxy.cs` — the `IWebProxy` implementation: proxies the 4 TMDB hosts, bypasses everything else
- `Configuration/PluginConfiguration.cs` — proxy type, host, port, credentials, enabled flag
- `Configuration/configPage.html` — admin dashboard settings UI

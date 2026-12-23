# Proxy configuration

SpotAPI accepts an optional proxy URL for its Python HTTP clients. A proxy is
not required for public catalogue requests or authenticated account access.
Configure the proxy when creating the client or catalogue, rather than passing
it to individual search calls.

## Set your proxy URL

Set the `SPOTAPI_PROXY` environment variable before running the examples.
Replace the example address with your own proxy endpoint:

```sh
export SPOTAPI_PROXY='http://proxy.example:8080'
```

In PowerShell:

```powershell
$env:SPOTAPI_PROXY = 'http://proxy.example:8080'
```

For an HTTP proxy that requires authentication, the URL has the form
`http://username:password@proxy.example:8080`. Percent-encode reserved
characters in the username and password. Keep real credentials out of source
control and logs. The variable is read explicitly by these examples; setting
it alone does not automatically configure SpotAPI.

## Public catalogue requests

Use an owned `Catalogue` session to reuse the configured connection:

```python
import asyncio
import os

from spotapi import Catalogue

async def main() -> None:
    async with Catalogue(proxy=os.environ["SPOTAPI_PROXY"]) as spotify:
        results = await spotify.search("Daft Punk", limit=5)
        for track in results.tracks:
            print(track.name)

asyncio.run(main())
```

## Authenticated account requests

Use your own existing Spotify session, with `SPOTIFY_COOKIE` set as described
in the [account guide](account.md):

```python
import asyncio
import os

from spotapi import Private

async def main() -> None:
    async with Private.from_cookies(
        os.environ["SPOTIFY_COOKIE"], proxy=os.environ["SPOTAPI_PROXY"]
    ) as account:
        print(await account.get_profile())

asyncio.run(main())
```

Only use a proxy you trust when sending authenticated traffic. Keep your
Spotify cookie private.

## Synchronous scripts

```python
import os

from spotapi import SyncCatalogue

with SyncCatalogue(proxy=os.environ["SPOTAPI_PROXY"]) as spotify:
    results = spotify.search("Daft Punk", limit=5)
    for track in results.tracks:
        print(track.name)
```

## Connection scope and troubleshooting

- Omit the `proxy` argument to use the normal connection configuration.
- If you borrow an existing client with `Catalogue(client)`, configure the
  proxy on that client first; do not also pass `proxy` to the catalogue.
  See [request and retry policy](transport.md) for client ownership.
- For connection errors, check the proxy URL, credentials and connectivity.
  An HTTP 429 is a rate-limit response: respect the service's limits rather
  than changing proxies to evade them.

SpotAPI passes the proxy URL to its underlying HTTP transport. Provider
availability and compatibility are not guaranteed.

## Optional proxy provider

!!! note "Sponsored resource: PROXYS.IO"
    [PROXYS.IO](https://proxys.io/?refid=463043){ rel="sponsored nofollow" } has been providing residential, mobile,
    ISP and datacenter proxies across 240+ countries since 2016. Flexible IP rotation,
    HTTP(S) and SOCKS5 support, API access and a free trial for developers and
    automation projects.

    **Exclusive discounts for SpotAPI users:**

    - **SPOT** — 10% off datacenter proxies.
    - **SPOTREZ** — 35% off residential proxies billed per GB.

    Paid sponsor · Affiliate link. SpotAPI may earn a commission from purchases.
    A paid proxy is not required to use SpotAPI; provider-specific compatibility
    has not been verified.

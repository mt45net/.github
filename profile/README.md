# MT45.NET · MT4 and MT5 developer tools

Connect a Python or C# application to an MT4 or MT5 broker server with the MT45.NET native SDK. Start with the offline quote examples below. Both calculate a midpoint and spread from the same fixture before you need a license or a demo account.

[Developer guide](https://github.com/mt45net/mt45-sdk-docs) · [中文文档](https://github.com/mt45net/mt45-sdk-docs/blob/main/README.zh-CN.md) · [Website and SDK evaluation](https://mt45.net/)

## Build your first integration

| Project | What you can do |
| --- | --- |
| [Python quote tools](https://github.com/mt45net/mt45-python) | Read bid and ask into a dataclass, calculate spreads and emit JSON. Python 3.10+. |
| [C# quote adapter](https://github.com/mt45net/mt45-dotnet) | Integrate a disposable session with a .NET 8 application and test it offline. |
| [Native API reference](https://github.com/mt45net/mt45-sdk-docs/blob/main/API.md) | Look up C functions for quotes, account metrics, open orders and session management. |

## Try without an account

```sh
git clone https://github.com/mt45net/mt45-python.git
cd mt45-python
python mt45_quotes.py
```

The output is a single JSON record labeled `fixture`. To connect a broker demo, follow the setup section in either example. Native targets include Windows x64 and Linux ARM64. The [troubleshooting guide](https://github.com/mt45net/mt45-sdk-docs/blob/main/TROUBLESHOOTING.md) covers library loading, symbol names and timeouts.

The open-source examples and the commercial SDK are distributed separately. No license key or trading credentials belong in a GitHub issue.

[Developer support](mailto:support@mt45.net) · [YouTube](https://www.youtube.com/@mt45net) · [X](https://x.com/mt45net)

MT45.NET is an independent software provider. Product names identify compatible platforms. We are independent of MetaQuotes.

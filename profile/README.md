# MT45.NET · Terminal-Free MT4 & MT5 Native SDK and Trade Copier (v4.21.1-LTS)

Connect Python, C# (.NET 8) or C/C++ applications directly to any MT4 or MT5 broker server without installing desktop terminals, or run the standalone single-file `.EXE` trade copier & multi-account group trade desk locally.

[📦 **Official GitHub Releases (Latest Downloads)**](https://github.com/mt45net/mt45-sdk-docs/releases/latest) · [Developer Docs](https://mt45net.github.io/mt45-sdk-docs/) · [中文文档](https://mt45net.github.io/mt45-sdk-docs/zh-cn.html) · [Global Portal](https://mt45.net/) · [中国区 EXE 跟单专站](https://cn.mt45.net/)

## Direct Latest Release Downloads (v4.21.1-LTS · RSA-2048 Signed)

| Package | Platform & Purpose | Direct GitHub Download |
| --- | --- | --- |
| `Mt45Direct_SDK_v1.zip` | Pure native machine-code SDK (`Win x64 .dll` + `Linux ARM64 .so`, 21 C-ABI exports, Python & C# wrappers) | [**Download Latest SDK (.zip)**](https://github.com/mt45net/mt45-sdk-docs/releases/latest/download/Mt45Direct_SDK_v1.zip) |
| `Mt45LocalCopier_v1.zip` | Windows x64 standalone `.EXE` sub-50ms MT4↔MT5 trade copier & 500-account single-line group desk | [**Download Windows Copier (.zip)**](https://github.com/mt45net/mt45-sdk-docs/releases/latest/download/Mt45LocalCopier_v1.zip) |
| `Mt45LocalCopier_macOS_v1.zip` | Linux ARM64 & Apple Silicon Mac (M1–M4 Docker) standalone trade copier & group desk | [**Download Mac / ARM64 Copier (.zip)**](https://github.com/mt45net/mt45-sdk-docs/releases/latest/download/Mt45LocalCopier_macOS_v1.zip) |

## Open-Source Examples & Documentation

| Project | What you can do |
| --- | --- |
| [Python quote tools](https://github.com/mt45net/mt45-python) | Read bid/ask into a dataclass, subscribe to real-time push callbacks, calculate spreads and emit JSON. Python 3.10+. |
| [C# quote adapter](https://github.com/mt45net/mt45-dotnet) | Integrate a disposable native session with a .NET 8 application and test it offline. |
| [Native C API reference (21 exports)](https://github.com/mt45net/mt45-sdk-docs/blob/main/API.md) | Full C ABI declarations: real-time tick push, fine slippage/fill-policy execution, contract specs, broker search & protocol demo creation. |

## Try offline without an account

```sh
git clone https://github.com/mt45net/mt45-python.git
cd mt45-python
python mt45_quotes.py
```

[Developer support](mailto:support@mt45.net) · [Telegram @mt45net](https://t.me/mt45net) · [YouTube](https://www.youtube.com/@mt45net) · [X](https://x.com/mt45net)

MT45.NET is an independent software provider. MetaTrader, MT4 and MT5 are referenced solely to indicate protocol compatibility. We have no affiliation with MetaQuotes Ltd.

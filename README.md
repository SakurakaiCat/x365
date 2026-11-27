> [!WARNING]
> **本仓库已停止更新（已归档）。** 本项目仅作为历史记录保留，不再接受功能更新、缺陷修复或安全维护。
>
> **免责声明：** 本项目按“现状”提供，不作任何明示或暗示的担保；作者不对使用、复制、修改或分发本项目及其衍生内容所导致的任何直接或间接损失承担责任。使用者应自行评估风险，并遵守所在地法律法规。
>
> **This repository is no longer maintained and has been archived.** It is retained for historical reference only; no further features, bug fixes, or maintenance will be provided.
>
> **Disclaimer:** This project is provided “as is,” without warranty of any kind. The author is not liable for any direct or indirect damages arising from the use, copying, modification, or distribution of this project or its derivative contents. Users are responsible for assessing the risks and complying with applicable laws.

<div align="center">
  <img src="assets/open-x365.svg" alt="Open X365" width="460">
</div>

# x365

x365 是一套基于 X365 协议的开源 VPN 客户端集合（monorepo，通过
git submodule 组织）。X365 协议在设计上受到其他 VPN / 代理隧道协议的
启发，但协议格式与全部实现均为本项目独立设计、独立开发，不基于任何
第三方客户端的源码；与任何第三方 VPN 服务商（包括名称相近的服务商）
没有任何隶属、授权或合作关系。本项目不捆绑任何服务器节点或账号凭证。

## 子仓库

| 子仓 | 说明 | 构建 |
| --- | --- | --- |
| [x365-core](https://github.com/SakurakaiCat/x365-core) | X365 协议核心：REALITY TLS 握手、XHTTP/HTTP-2 全双工隧道（兼容 HTTP/1.1 chunked）、SOCKS5 入口、`x365://` URI 解析（Go module `github.com/SakurakaiCat/x365-core`） | `go build ./...` |
| [x365-cli](https://github.com/SakurakaiCat/x365-cli) | 账号登录并导出 `x365://` 节点链接（Go CLI + Python 参考实现） | `go build ./x365-cli` / `python3 python-cli/x365.py --help` |
| [x365-desktop](https://github.com/SakurakaiCat/x365-desktop) | Windows 桌面客户端（Wails + Wintun tun2socks） | 见仓内 README |
| [x365-mobile](https://github.com/SakurakaiCat/x365-mobile) | gomobile 绑定（Android 客户端的 Go 层） | `gomobile bind` |
| [x365-android](https://github.com/SakurakaiCat/x365-android) | Android 客户端（VpnService + hev-socks5-tunnel） | 见仓内 README |

克隆：

```sh
git clone --recurse-submodules https://github.com/SakurakaiCat/x365.git
```

## 协议概览

X365 协议的完整描述见 [x365-core/README.md](x365-core/README.md)：SOCKS5 →
XHTTP/HTTP-2 全双工流（默认）或 HTTP/1.1 chunked 分帧（gRPC 语义外观）
→ X365 二进制头（寻址 + 认证）→ TLS 1.3 + REALITY 握手（Chrome 120 指纹）。

账号服务接入协议（登录、取节点）的摘要见
[x365-cli/x365-cli/README.md](x365-cli/x365-cli/README.md)。

## License

MIT，详见 [LICENSE](LICENSE)。

## 免责声明

本项目仅供学习与研究网络协议使用。使用者应遵守所在地区的法律法规，
本项目作者不对任何使用行为承担责任。

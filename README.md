![Mohammad Gharib | AI and Network Security | Doctor Doom](./doom-profile.svg)

I’m **Mohammad Gharib**, an MSc student in Artificial Intelligence. I studied Computer Engineering at Sharif University of Technology. My research interests center on how machine learning can help detect attacks in network traffic.

I also build desktop tools for real networks. One question I keep coming back to is simple. When an app says *connected*, what has it actually checked?

### Featured project  ·  [v2ray-simple](https://github.com/zgodxxfatherz/v2ray-simple)

A lightweight Electron client for Xray-core. It turns VLESS, VMess and Trojan links into configurations, manages the system proxy and cleans up when the app exits.

The connection test sends an HTTP request through SOCKS5 and TLS. That catches a failure a local port check can miss — a running proxy that cannot reach its destination.

<details>
<summary><strong>Implementation notes</strong></summary>

- The client checks for port conflicts before launching Xray.
- The parser handles Reality, WebSocket, gRPC, HTTPUpgrade, H2 and TCP.
- The Windows 7/8 build pins compatible Electron and Xray versions.
- Offline tests check generated configurations without live server credentials.

</details>

### Research and tools

| Area | What I work with |
| --- | --- |
| Machine learning | Python, NumPy, Matplotlib, Jupyter, Kaggle |
| Network security | Traffic classification, intrusion detection, fuzzy inference |
| Desktop development | JavaScript, Node.js, Electron, PowerShell, Git |

For a bug report or a technical question, [open an issue](https://github.com/zgodxxfatherz/v2ray-simple/issues).

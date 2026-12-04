<h1 align="center">Anderson Fernandes do Nascimento</h1>

<p align="center">
  <a href="https://github.com/afernandes">
    <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&duration=3500&pause=900&color=512BD4&center=true&vCenter=true&width=620&height=40&lines=Software+Engineer+%C2%B7+.NET+%2F+C%23;Blazor+%C2%B7+.NET+MAUI+%C2%B7+ASP.NET+Core;Building+open-source+libraries+for+.NET+10;Consultant+Software+Developer+%40+TOTVS" alt="Typing animation: Software Engineer, .NET, Blazor, MAUI" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/anderson-fernandes-do-nascimento"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.nuget.org/profiles/AndersonN"><img src="https://img.shields.io/badge/NuGet-004880?style=for-the-badge&logo=nuget&logoColor=white" alt="NuGet packages" /></a>
  <a href="https://afernandes.github.io/Omni.Blazor/"><img src="https://img.shields.io/badge/Omni.Blazor_Showcase-512BD4?style=for-the-badge&logo=blazor&logoColor=white" alt="Omni.Blazor live showcase" /></a>
  <img src="https://img.shields.io/badge/S%C3%A3o_Paulo,_Brazil-2E7D32?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location: São Paulo, Brazil" />
</p>

---

## About me

Software engineer from São Paulo, Brazil, working as a **Consultant Software Developer at [TOTVS](https://github.com/totvs)**.
I spend most of my time in the **.NET ecosystem** — from Blazor and .NET MAUI front-ends to ASP.NET Core back-ends, data access and developer tooling —
and I like turning recurring problems from enterprise and retail (POS) systems into **reusable, well-tested open-source libraries**.

- 🧱 **Currently building:** the *Omni* family — Blazor components, a reporting engine, a workflow engine and auto-generated APIs for .NET 10
- 🛒 **Domain experience:** ERP and point-of-sale systems, peripherals (barcode scanners, thermal printers, TEF/pinpad), offline-first devices
- 🧭 **What I care about:** DDD, clean boundaries, Native AOT/trimming-friendly code, accessibility and a great developer experience
- 💬 **Ask me about:** C#, Blazor, .NET MAUI, micro-ORMs, extensibility/plugin architectures, hot-reload and RPC over SignalR

---

## Featured projects

### 🎨 UI & application platform

| Project | Description | |
|---|---|---|
| [**Omni.Blazor**](https://github.com/afernandes/Omni.Blazor) | Modern Blazor component library for .NET 10 — 210+ components, design tokens, light/dark mode, runtime accent palettes, AI/chat components, no Bootstrap dependency. [Live showcase →](https://afernandes.github.io/Omni.Blazor/) | [![NuGet](https://img.shields.io/nuget/v/AndersonN.Omni.Blazor?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/AndersonN.Omni.Blazor) |
| [**Omni.Report**](https://github.com/afernandes/Omni.Report) | Banded reporting engine for .NET 10 with code-first, canvas and visual Blazor designer authoring; renders to PDF, XLSX, DOCX, HTML, ESC/POS and more, with charts, KPIs, matrices and barcodes. | ![C#](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet) |
| [**Omni.Workflows**](https://github.com/afernandes/Omni.Workflows) | Product-agnostic workflow engine with a Blazor Studio (infinite canvas, live step-by-step debugger) and an embeddable headless runtime. | ![C#](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet) |

### ⚙️ Back-end, data & architecture

| Project | Description | |
|---|---|---|
| [**TramaSql**](https://github.com/afernandes/TramaSql) | Micro-ORM with explicit SQL and optional strict mapping — catches missing columns, composes parameterized fragments and adopts incrementally next to ADO.NET or Dapper. | [![NuGet](https://img.shields.io/nuget/v/TramaSql?include_prereleases&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/TramaSql) |
| [**Omni.AutoApi**](https://github.com/afernandes/Omni.AutoApi) | Exposes application services as HTTP controllers automatically and consumes them through typed clients (runtime proxy or source-generated) across Server, Blazor and MAUI. | [![NuGet](https://img.shields.io/nuget/v/AndersonN.Omni.AutoApi.AspNetCore?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/AndersonN.Omni.AutoApi.AspNetCore) |
| [**Extensio**](https://github.com/afernandes/Extensio) | Brings the Dynamics 365 / X++ *Chain of Command* extensibility model to C#: intercept and wrap methods without touching the base code, with Lua and hot-reloadable C# scripting. | [![NuGet](https://img.shields.io/nuget/v/Extensio.Core?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Extensio.Core) |
| [**RpcKit**](https://github.com/afernandes/RpcKit) | Typed bidirectional RPC over SignalR for multi-surface systems — MAUI ↔ server, peer-to-peer relay and browser → local hardware (pinpad, thermal printer) routed by capability. | ![SignalR](https://img.shields.io/badge/SignalR-512BD4?logo=dotnet) |
| [**Engine.Scripting**](https://github.com/afernandes/Engine.Scripting) | C# script hot-reload on CoreCLR using collectible `AssemblyLoadContext`, with state preservation — for game engines, automation hosts or business-rule runtimes. | ![C#](https://img.shields.io/badge/.NET-CoreCLR-512BD4?logo=dotnet) |
| [**ConnectionFactory.NET**](https://github.com/afernandes/ConnectionFactory.NET) | Lightweight data-access framework with iBATIS-like features, without XML. | [![Stars](https://img.shields.io/github/stars/afernandes/ConnectionFactory.NET?style=flat&logo=github)](https://github.com/afernandes/ConnectionFactory.NET) |

### 📱 Devices, .NET MAUI & tooling

| Project | Description | |
|---|---|---|
| [**GlobalKeyboardCapture.Maui**](https://github.com/afernandes/GlobalKeyboardCapture.Maui) | Application-wide physical keyboard capture for .NET MAUI — typed hotkeys, keyboard-wedge barcode scanners, key sequences and Windows global hotkeys. | [![NuGet](https://img.shields.io/nuget/v/GlobalKeyboardCapture.Maui?logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui) |
| [**Omni.FaceId**](https://github.com/afernandes/Omni.FaceId) | Offline, on-device 1:N face identification with liveness (anti-spoofing) on ONNX Runtime — designed for self-checkout scenarios. | ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?logo=onnx&logoColor=white) |
| [**ClefExplorer**](https://github.com/afernandes/ClefExplorer) | Desktop viewer for structured CLEF (Compact Log Event Format) logs, with auto-update. Available on the [Microsoft Store](https://www.microsoft.com/store/apps/9MVZN1HVJ230). | ![Windows](https://img.shields.io/badge/Windows-0078D4?logo=windows&logoColor=white) |
| [**DiscoveryDeviceAndroid**](https://github.com/afernandes/DiscoveryDeviceAndroid) | Visual Studio extension to discover, pair and connect Android devices over Wi-Fi via mDNS, QR code or pairing code. | ![Visual Studio](https://img.shields.io/badge/VS_Extension-5C2D91?logo=visualstudio&logoColor=white) |

<p align="right"><a href="https://github.com/afernandes?tab=repositories">See all repositories →</a></p>

---

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,html,css,js,ts,lua&perline=7" alt="Languages: C#, .NET, HTML, CSS, JavaScript, TypeScript, Lua" />
  <br />
  <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,docker,azure,git,githubactions,visualstudio,vscode,androidstudio&perline=10" alt="Tools: PostgreSQL, MySQL, SQLite, Docker, Azure, Git, GitHub Actions, Visual Studio, VS Code, Android Studio" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white" alt="Blazor" />
  <img src="https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET MAUI" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="Entity Framework Core" />
  <img src="https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="SignalR" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square" alt="SQL Server" />
  <img src="https://img.shields.io/badge/SkiaSharp-3D3D3D?style=flat-square" alt="SkiaSharp" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/xUnit-512BD4?style=flat-square" alt="xUnit" />
</p>

---

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg" />
    <img src="./profile-summary-card-output/github/0-profile-details.svg" alt="Profile details: contributions over time" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg" />
    <img src="./profile-summary-card-output/github/3-stats.svg" alt="GitHub stats" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/2-most-commit-language.svg" />
    <img src="./profile-summary-card-output/github/2-most-commit-language.svg" alt="Most committed languages" width="49%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=afernandes&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D" />
    <img src="https://streak-stats.demolab.com/?user=afernandes&theme=default&hide_border=true&date_format=j%20M%5B%20Y%5D" alt="Contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/afernandes/afernandes/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/afernandes/afernandes/output/github-snake.svg" alt="Snake eating the contribution graph" />
  </picture>
</p>

---

<p align="center">
  <i>Open to collaboration on .NET open-source projects — issues and pull requests are welcome.</i>
  <br /><br />
  <img src="https://komarev.com/ghpvc/?username=afernandes&style=flat-square&color=512BD4&label=profile+views" alt="Profile views" />
</p>

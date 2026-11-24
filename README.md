<div align="center">

  <h1>👋 Hi, I'm Ahmet Light</h1>
  <p><strong>Software Engineer • Game Engine & Systems Developer • Low-Latency Architect</strong></p>

  <p>
    <a href="mailto:ahmetlight35@gmail.com"><img src="https://img.shields.io/badge/Email-ahmetlight35%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
    <a href="https://github.com/AhmetLight"><img src="https://img.shields.io/badge/GitHub-AhmetLight-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
    <img src="https://img.shields.io/badge/Status-Open_to_Opportunities-00C853?style=for-the-badge" alt="Status" />
  </p>

</div>

---

### 🚀 About Me

I am a software engineer specialized in **systems programming**, **real-time game engine architecture**, and **high-performance computing**. I enjoy building software from the hardware up—focusing on deterministic physics loops, SIMD optimizations, zero-GC memory allocation patterns, and modular developer tooling.

- 💻 **Core Focus:** Game engine architecture (2D/3D), graphics pipelines, Roslyn live hot-reloading, and low-latency C#/.NET 9 & C systems.
- ⚡ **Engineering Principles:** Zero Gen0/Gen1 GC allocations on hot paths, decoupled Service Locator patterns, clean API design, and automated test-driven verification.
- 🎯 **Current Endeavors:** Expanding real-time rendering features (CSM shadows, SSAO, PBR), custom tooling, and high-throughput systems.

---

### 🛠️ Tech Stack & Skills

<div align="center">

| Domain | Technologies & Tools |
| :--- | :--- |
| **Languages** | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-CC292B?style=flat-square&logo=microsoft-sql-server&logoColor=white) |
| **Runtimes & Frameworks** | ![.NET 9](https://img.shields.io/badge/.NET%209-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white) ![ImGui](https://img.shields.io/badge/Dear%20ImGui-000000?style=flat-square) ![Roslyn](https://img.shields.io/badge/Roslyn%20Compiler-512BD4?style=flat-square) |
| **Physics & Systems** | ![BepuPhysics v2](https://img.shields.io/badge/BepuPhysics%20v2.4-SIMD%20Physics-orange?style=flat-square) ![Zero-GC](https://img.shields.io/badge/Memory-Zero--GC%20Object%20Pools-brightgreen?style=flat-square) |
| **Dev Tools & Platforms** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?style=flat-square&logo=visual%20studio&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual%20studio%20code&logoColor=white) ![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |

</div>

---

### 🌟 Featured Engineering Projects

#### 🎮 [LightEngine — Hybrid 2D + 3D Game Engine & Editor](https://github.com/AhmetLight/LightEngine)
> *A modular, low-spec 2D & 3D hybrid game engine and interactive docking editor in C# / .NET 9.*

- **Hybrid Architecture:** Decoupled Service Locator pattern (`Engine.Services`) enabling clean testability, deterministic 60Hz physics accumulation, and zero Gen0/Gen1 GC spikes via `ObjectPool<T>` pre-allocations.
- **3D Atmospheric Pipeline:** Blinn-Phong & PBR specular workflows, Cascaded Shadow Maps (CSM), baked static radiosity lightmaps, procedural terrain sampling, and post-processing (Bloom, FXAA, SSAO).
- **Physics Dynamics:** Integrated high-speed SIMD unmanaged physics (**BepuPhysics v2.4**) alongside custom character controllers and 2D collision layers.
- **In-Memory Roslyn Scripting:** Hot-reloads gameplay scripts at runtime with automated state preservation and reflection-based dynamic ImGui inspectors.
- **Docking Visual Editor:** Custom multi-viewport workspace built on `cimgui` DockBuilder with one-click snapshot Play/Stop scene restoration.

```bash
git clone https://github.com/AhmetLight/LightEngine.git
dotnet run --project LightEngine.Editor/LightEngine.Editor.csproj
```

---

#### ⚡ [C Algorithms & Data Structures](https://github.com/AhmetLight/Siralama-ve-Trie-ProjeOdevi)
> *Empirical runtime benchmarking and prefix-tree data structure implementations in pure C.*

- **Empirical Sorting Benchmark:** Comparative execution analysis between Insertion Sort ($O(n^2)$ adaptive) and Selection Sort ($O(n^2)$ minimal write swaps) on identical randomized datasets ($N=500$) using high-precision CPU clock instrumentation.
- **Alternating Extremal Interleaver:** Dual-pointer traversal (`bas`/`son`) generating interleaved max-min wavefront sequences.
- **Dynamic Prefix Tree (Trie):** Memory-safe 26-ary tree with $O(L)$ insertion and prefix retrieval using `calloc` node allocation.

---

### 📊 GitHub Activity & Metrics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=AhmetLight&show_icons=true&theme=transparent&hide_border=true&title_color=58A6FF&text_color=C9D1D9&icon_color=58A6FF" alt="Ahmet's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AhmetLight&layout=compact&theme=transparent&hide_border=true&title_color=58A6FF&text_color=C9D1D9" alt="Top Languages" />
</div>

---

<div align="center">
  <p>📫 <em>Feel free to reach out via <a href="mailto:ahmetlight35@gmail.com">ahmetlight35@gmail.com</a> for software engineering opportunities, engine development, or collaborations!</em></p>
</div>

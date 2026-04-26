<!--
  相变晶 (PhasetransCrystal) · 核心 + DLC 模组生态
  NeoForge · Minecraft 26.1 · Java 25 · 自成体系
  最后更新: 2026-04
-->

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=FF6B35&center=true&vCenter=true&width=750&lines=PhasetransCrystal;核心+附属+DLC+生态;Minecraft+26.1+·+Java+25;NeoForge+·+科技+魔法+自成体系" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://github.com/PhasetransCrystal"><img src="https://img.shields.io/badge/GitHub-相变晶-181717?logo=github" alt="GitHub 组织"></a>
  <a href="https://modrinth.com/organization/phasetranscrystal"><img src="https://img.shields.io/badge/Modrinth-相变晶-00AF5C?logo=modrinth" alt="Modrinth"></a>
  <a href="https://www.curseforge.com/members/phasetranscrystal"><img src="https://img.shields.io/badge/CurseForge-相变晶-F16436?logo=curseforge" alt="CurseForge"></a>
  <a href="https://www.gnu.org/licenses/lgpl-3.0.html"><img src="https://img.shields.io/badge/License-LGPLv3-blue.svg" alt="License: LGPLv3"></a>
  <!-- <a href="https://discord.gg/phasetranscrystal"><img src="https://img.shields.io/badge/Discord-社区-5865F2?logo=discord&logoColor=white" alt="Discord"></a>-->
  <a href="https://github.com/PhasetransCrystal/.github/blob/main/CODE_OF_CONDUCT.md"><img src="https://img.shields.io/badge/Contributor-Covenant-2b9348" alt="Code of Conduct"></a>
</p>

---

## 🧬 欢迎来到相变晶 · 核心 + DLC 模组生态

**相变晶 (PhasetransCrystal)** 是一个基于 **NeoForge**、面向 **Minecraft 26.1** 和 **Java 25** 的开源模组组织。我们实践 **一核心 + 多附属（DLC 模式）** 的模块化设计哲学，打造一个 **完全自成体系** 的大型科技魔法模组生态。

- **⚛️ 核心模组（BreakdownKernel）**：提供所有基础系统——相变能量 API、多方块框架、物质转换机制、数据驱动配方、渲染引擎及世界生成规则。**仅安装核心即可获得完整的基础体验**（如基础机器、矿石、工具）。
- **💎 附属模组（Breakdown DLC）**：每个 DLC 都是一个独立的模组，通过添加新的维度、物种、科技树或魔法流派来扩展游戏内容。**可以按需加载，互不干扰**。
- **🔗 自成体系**：我们不依赖任何第三方大型模组（如 Create、Mekanism、GregTech）。所有科技、魔法、物流、能量存储均由 **相变晶核心及附属** 自行实现，确保高度可控与紧密集成的游戏体验。
- **🚀 面向未来**：目标版本 **26.1** + **Java 25**，充分利用现代 Java 的语言特性和 JVM 优化，为玩家带来更流畅、更稳定的模组体验。

---

## 🧩 DLC 式模块化架构

| 角色 | 模组名称 | 描述 | 状态 |
|------|----------|------|------|
| **核心** | **[BreakdownKernel](https://github.com/PhasetransCrystal/BreakdownKernel)** | 相变晶生态的基石。包含所有基础内容：相变能量系统、矿石/材料、基础机器（粉碎/熔炼/相变反应器）、工具/装备、世界生成、数据驱动系统。**必装**。 | 🟢 稳定版 (26.1) |
| **科技 DLC** | **[BreakdownTech: Induction](https://github.com/PhasetransCrystal/BreakdownTech-induction)** | 添加高级电力产线、自动化装配线、多方块反应堆、跨维度物流。解锁“感应科技”阶段。 | 🟡 规划中 |
| **魔法 DLC** | **[BreakdownMagic: Alchemy](https://github.com/PhasetransCrystal/BreakdownMagic-alchemy)** | 添加晶化仪式、法阵绘图、元素共鸣、咒术构造体。解锁“晶化魔法”阶段。 | 🟡 规划中 |
| **维度 DLC** | **[BreakdownWorld: Void](https://github.com/PhasetransCrystal/BreakdownWorld-void)** | 添加“虚空晶界”维度，包含新生物群系、矿石、结构和 BOSS。扩展探索内容。 | 🟡 规划中 |
| **整合包 DLC** | **[BreakdownPack: Epoch](https://github.com/PhasetransCrystal/BreakdownPack-epoch)** | 官方整合包（基于 PhaseCore + 所有 DLC），提供魔改任务线、进度树和定制配方。 | 🟡 规划中 |
| **兼容 DLC** | **[BreakdownCompat](https://github.com/PhasetransCrystal/BreakdownCompat)** | （可选）提供与 JEI、TOP、JourneyMap、以及热门的 Create/Mekanism 的桥接（仅当用户自行安装这些模组时生效）。不破坏自成体系。 | 🟡 规划中 |

> 💡 **理念**：玩家可以仅下载核心体验完整但不复杂的游戏内容；安装 DLC 后自动扩展科技/魔法树，不会产生内容冲突。所有 DLC 共享同一个 API 和能量单位（**相变能**），无缝协同。

---

## ⚙️ 技术栈

| 领域 | 选型与说明 |
|------|------------|
| **平台** | NeoForge (NeoDevGradle) |
| **Minecraft 版本** | **26.1**（前瞻锁定，跟随最新稳定版） |
| **Java 版本** | **Java 25**（充分利用 record、sealed classes、pattern matching、FFM API 等） |
| **核心 API 设计** | 模块化服务注册、事件总线、数据附件系统（类似 Data Components 但自定义） |
| **渲染** | 基于顶点缓冲的自定义渲染器 + 着色器管线，高效支持多方块动态纹理 |
| **数据驱动** | JSON + Data Pack，所有配方、结构、仪式、研究树均可覆写 |
| **性能** | 异步世界生成、机器网络增量更新、内存池管理 |

---

## 📦 自成体系的意义

为什么我们不依赖其他大型模组？

- **控制权**：所有机制（物流、能源、自动化、存储、魔法）由我们统一设计，保证风格一致、数值平衡。
- **可维护性**：避免因第三方模组更新导致的 Breaking Change，玩家无需折腾兼容性。
- **整合包友好**：魔改者只需面对一套系统，所有内容均可通过 Breakdown 的数据包系统统一调整。
- **轻量可选**：不喜欢某个子系统？直接不安装对应的 DLC 即可，核心仍可单独游玩。

当然，我们通过 **BreakdownCompat** 提供**模组兼容**（例如将相变能转换为 RF），但这完全可选，不破坏核心体验。

---

## 🤝 如何参与

我们欢迎：Java 25 开发者、纹理/模型作者、整合包魔改师、文档贡献者。

### 贡献指南
- 所有仓库均要求 Java 25 编译，使用 Gradle 8.x + NeoGradle。
- 代码风格：Google Java Style，使用 Spotless 检查。
- 提交前请运行 `gradle test` 和 `gradle spotlessCheck`。
- 阅读对应仓库的 `CONTRIBUTING.md`。

<!-- ### 社区 -->
<!-- 💬 [Discord](https://discord.gg/phasetranscrystal) – 开发讨论、DLC 投票、内测 -->
<!-- 🗂️ [GitHub Discussions](https://github.com/orgs/PhasetransCrystal/discussions) – 架构设计与 DLC 提案 -->
<!-- 🐦 [X (Twitter)](https://twitter.com/PhasetransCry) – 版本预览与开发日志 -->

### 行为准则
遵守 [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/)。

---

## 📄 许可证

- **代码** (BreakdownKernel 及所有 DLC 模组)：**[GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.html)** (LGPLv3)  
- **资产** (纹理、模型、音效、语言文件)：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **整合包**：整体 [ARR](https://choosealicense.com/no-permission/)，但内部模组遵循各自许可证。

---

## 🙏 致谢

感谢以下项目和社区为相变晶提供灵感和技术基础：

- [NeoForge](https://neoforged.net/) – 模组平台基石
- [OpenJDK](https://openjdk.org/) – Java 25 的持续演进

---

<p align="center">
  <b>相变晶 · 核心与 DLC 共创科技魔法纪元</b><br>
  <sub>© 2026 PhasetransCrystal 组织 · LGPL v3 & CC BY-NC-SA · 26.1 / Java 25 · NeoForge</sub>
</p>

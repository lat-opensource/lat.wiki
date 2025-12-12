# 🧠 LAT Wiki 首页

欢迎来到 **LATX (LoongArch Architecture Translator)** 项目的 Wiki！

LAT 是一个面向 LoongArch 平台的二进制翻译器，用于在 LoongArch 上运行来自其他架构的应用程序。本 Wiki 提供关于 LAT 的原理、使用方式、调试方法和开发指南，帮助用户深入理解并有效使用本项目。

---

## 🚀 快速导航（Quick Navigation）

> 如果你是第一次接触 LAT，从这里开始：

- 调试与问题定位指南（TODO）
- 编译与运行（TODO）
- 常见问题 FAQ（TODO）

---

## 📘 项目简介（Overview）

- **LAT 是什么？它能做什么？**  
  LAT 负责在 LoongArch 平台上运行来自其他 CPU 架构的二进制程序，通过动态二进制翻译技术实时生成可执行代码，并将动态生成的指令缓存成静态文件，提高后续运行效率。

- **特点：**
  - 面向 LoongArch 优化的翻译流程  
  - 关注兼容性、稳定性与工程可落地性  
  - 强调调试方法与问题归因  
  - 支持 OS 等平台差异、系统调用、内存模型等多方面的兼容处理

- **典型工作流程：**  
  Fetch → Decode → Translate → Optimize → Execute → Cache

更多内容将逐步完善。

---

## 🛠️ 使用指南（User Guide）

用户相关文档将随着功能完善逐步开放：

- 运行参数与示例（TODO）



---

## 🔍 深入理解 LAT（Technical Deep Dive）

> 面向开发者与贡献者的技术分类文档

- 调试与问题定位指南
- 与 QEMU-TCG 的对比验证方法（TODO）

还需要什么文档？也许可以听听大家的声音。

---

## 🧩 指令集支持情况（ISA Support）

- 支持程度矩阵（TODO）
- 未支持指令收集（TODO）
- 指令语义验证方法（TODO）

---

## 🤝 贡献指南（For Contributors）

LAT 欢迎社区参与。以下文档将指导你如何参与开发：

- 代码结构说明（TODO）
- 开发环境建议与依赖（TODO）
- 如何参与 Issue / PR（TODO）
- [Commit 规范与编码风格](./COMMIT_CONVENTION.md)

---

## 📝 项目版本与发布（Releases）

- 发布/里程碑策略（TODO）
- 回归测试（TODO）

---

## 📚 外部资源（References）

- LoongArch 相关公开文档 （TODO）
- Loongson ABI 文档  （TODO）
- QEMU / Unicorn / Box64 等相关项目 （TODO）

---

## 📫 社区与支持

- 技术讨论与提问：请使用 GitHub Issues  
- 贡献讨论：GitHub Pull Requests  
- 若你在调试中遇到无法定位的问题，欢迎提交 Issue（需附复现信息）

---

LAT 项目仍在迭代中，Wiki 将持续补充完善。欢迎贡献文档、调试经验和改进建议！

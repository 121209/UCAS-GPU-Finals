# 中国科学院大学《GPU 架构与编程》历年试题

按学期整理的中文试题。**纯试题版**供独立作答，**校注版**在相关题目选项后用【注】标明歧义、缺失条件、选项错误和建议改法。部分校注会给出修正后的数值。校注为整理者复核意见，供对照原卷使用。

## 期末试题

| 学期 | 纯试题版 | 校注版 | 收录范围 |
| --- | --- | --- | --- |
| 2026 秋 | [试题](./GPU架构与编程_2026秋_期末试题.pdf) | — | 第 1–50 题 |
| 2025 秋 | [试题](./GPU架构与编程_2025秋_期末试题.pdf) | [32 条注释](./校注版/GPU架构与编程_2025秋_期末试题_校注版.pdf) | 第 1–50 题及第 51–60 题加分题 |
| 2024 秋 | [试题](./GPU架构与编程_2024秋_期末试题.pdf) | [34 条注释](./校注版/GPU架构与编程_2024秋_期末试题_校注版.pdf) | 第 1–14 题，共 49 道小题 |
| 2023 秋 | [试题节选](./GPU架构与编程_2023秋_期末试题_节选.pdf) | [31 条注释](./校注版/GPU架构与编程_2023秋_期末试题_节选_校注版.pdf) | 第 1–12、14、15、17 题，共 41 道小题 |

## 期中试题

| 学期 | 纯试题版 | 校注版 | 收录范围 |
| --- | --- | --- | --- |
| 2023 秋 | [试题节选](./GPU架构与编程_2023秋_期中试题_节选.pdf) | [25 条注释](./校注版/GPU架构与编程_2023秋_期中试题_节选_校注版.pdf) | 按课程模块编号，去重后 68 题 |

## 整理说明

- 2023 年期中材料按模块分组，M2-7 表示模块 2 第 7 题，M5A、M5B 区分两组同编号题。M20-10 和 M20-12 内容相同，合并收录。原材料中部分页缺失，题号不连续，M4-13、M5A-4、M5B-2 的选项有遮挡。
- 2023、2024 年的英文题干已译为中文，部分示意图按题意重绘。原题中的代码、计量单位与选项可能存在歧义。
- 2023 年期末第 13 题缺页，第 16 题内容不全，均未收录。第 5.3、17.2 题的部分选项和第 7.5 题的部分代码受拍摄遮挡，按现有整理稿还原，仍待原卷核实。
- 2024 年期末第 2.5 题的 D 项被遮挡，保留缺项标记。
- 本仓库依据课堂照片、录屏整理稿和试卷照片编排，供自测使用。如有出入，以原卷为准。

## 校注参考

- [NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html) · [PTX Compiler API](https://docs.nvidia.com/cuda/ptx-compiler-api/)
- [NVIDIA Volta 架构白皮书](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-product-literature/volta-architecture-whitepaper.pdf) · [AMD CDNA 波前与工作组](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/develop/conceptual/cdna/pipeline-metrics.html)
- [Triton 配置参数](https://triton-lang.org/main/python-api/generated/triton.Config.html) · [Fused Softmax 示例](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)

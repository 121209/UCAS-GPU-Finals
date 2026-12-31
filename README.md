# 中国科学院大学《GPU 架构与编程》历年试题

**纯试题版**保留原题语言，不附答案。2023 年期中和期末为英文节选，2024 年期末以英文为主，第 1 题和第 11 题沿用原卷中文。2025、2026 年期末为中文。

**中文校注版**按相同题号整理，在有歧义、条件缺失或选项有误的题目后用【注】说明。部分校注给出修正数值，建议做完后再对照。校注为整理者的复核意见。

## 期末试题

| 学期 | 纯试题版 | 中文校注版 | 收录范围 |
| --- | --- | --- | --- |
| 2026 秋 | [中文试题](./GPU架构与编程_2026秋_期末试题.pdf) | — | 第 1–50 题 |
| 2025 秋 | [中文试题](./GPU架构与编程_2025秋_期末试题.pdf) | [32 条注释](./校注版/GPU架构与编程_2025秋_期末试题_校注版.pdf) | 第 1–50 题及第 51–60 题加分题 |
| 2024 秋 | [原题重排（英、中）](./GPU架构与编程_2024秋_期末试题.pdf) | [34 条注释](./校注版/GPU架构与编程_2024秋_期末试题_校注版.pdf) | 第 1–14 题，共 49 道小题 |
| 2023 秋 | [英文节选](./GPU架构与编程_2023秋_期末试题_节选.pdf) | [31 条注释](./校注版/GPU架构与编程_2023秋_期末试题_节选_校注版.pdf) | 第 1–12、14、15、17 题，共 41 道小题 |

## 期中试题

| 学期 | 纯试题版 | 中文校注版 | 收录范围 |
| --- | --- | --- | --- |
| 2023 秋 | [英文节选](./GPU架构与编程_2023秋_期中试题_节选.pdf) | [25 条注释](./校注版/GPU架构与编程_2023秋_期中试题_节选_校注版.pdf) | 按课程模块编号，去重后 68 题 |

## 整理说明

- 2023 年期中材料按模块分组，M2-7 表示模块 2 第 7 题，M5A、M5B 区分两组同编号题。M20-10 和 M20-12 内容相同，合并收录。原材料中部分页缺失，题号不连续，M4-13、M5A-4、M5B-2 的选项有遮挡。
- 2023 年期末第 13 题缺页，第 16 题内容不全，均未收录。第 5.3、6.6、9.4、17.2 题的部分选项被遮挡，英文版用 `[obscured]` 标出。第 7.5 题代码据相邻画面整理，局部仍待核实。
- 2024 年期末第 2.5 题的 D 项被遮挡，保留缺项标记。
- 以上 PDF 根据课堂照片、录屏整理稿及试卷照片重新排版，非官方原始文件。部分示意图已重绘，英文拼写、符号及代码尽量照录。中文校注版中部分缺失内容依据整理稿补录，以原卷为准。

## 校注参考

- [NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html) · [PTX Compiler API](https://docs.nvidia.com/cuda/ptx-compiler-api/)
- [NVIDIA Volta 架构白皮书](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-product-literature/volta-architecture-whitepaper.pdf) · [AMD CDNA 波前与工作组](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/develop/conceptual/cdna/pipeline-metrics.html)
- [Triton 配置参数](https://triton-lang.org/main/python-api/generated/triton.Config.html) · [Fused Softmax 示例](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)

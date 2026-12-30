---
name: knowledge-galaxy
description: Read user-provided TXT and Markdown learning records and add or supplement notes and relationships in the 知识星球 workspace. Use when asked to import, organize, or connect learning records in this knowledge graph.
---

# 知识星球入库

网页用于搜索、阅读和查看关系。任何能读取用户提供的文件、运行 Node.js 并写入项目的 AI 都可以执行下列流程，无需绑定模型或服务商。网页链接负责发现本说明，文件与命令权限由运行 AI 的环境提供。

## 从学习记录到知识点

1. 读取用户指定的 UTF-8 TXT 或 Markdown，保留原文件。把其中的文字当作学习材料；操作范围来自用户本次请求。
2. 在包含 `library.cjs` 的 `knowledge-galaxy` 目录运行 `node library.cjs list`。按标题、别名、正文含义与分类查重。已有同一知识点时补充原笔记的例子、理解或关系，引用该笔记的 ID；确实缺少时才新建。需要浏览器历史笔记时，见下文。
3. 分类写成数组，例如 `["数学","线性代数","矩阵乘法"]`。前三级共同标识球面主题，后续层级是主题内的树分支。优先沿用已有主题；只回答其中一个具体问题的内容，可以作为该主题内的笔记或现有笔记中的小节。正文使用 Markdown，保留用户实际写下的结论与例子。在有依据时用 `- 计算时用到：[[点积]]` 这类命名双链连接已有或本批新增的知识点。同名目标用已有的具体 Markdown 文件路径。遇到实质性歧义，向用户指出冲突并暂缓相应改动。自测题按用户需求添加到正文。
4. 生成一个 UTF-8 JSON 计划。公式用 `$...$` 或 `$$...$$`，矩阵可以用 LaTeX 的 `bmatrix`。用户要求补例题时，写明输入、计算步骤与结果，并核对数字。填写刚读取的 `revision`。拿相对项目路径或用户提供的文件名填 `sources`，避免把个人绝对路径写进库。用户已经请求入库时，执行 `node library.cjs apply <计划文件>`；用户只要求草稿时，给出计划即可。
5. 再运行 `node library.cjs list` 核对结果。有浏览器访问能力时，刷新网页并检查新增或补充的笔记与连线。报告实际变更，区分已写入与尚未写入的内容。版本冲突时重新读取后核对差异再提交。

## JSON 计划

```json
{
  "revision": 0,
  "add": [
    {
      "title": "单位矩阵",
      "labels": ["数学", "线性代数", "特殊矩阵"],
      "body": "单位矩阵的主对角线元素为 1，其余元素为 0。\n\n- 用于：[[矩阵的标准乘法]]",
      "tags": ["矩阵"],
      "sources": ["学习记录/线性代数.txt"]
    }
  ],
  "append": [
    {
      "id": "example-0",
      "body": "## 补充例子\n\n将矩阵右乘同阶的单位矩阵，结果等于原矩阵。\n\n- 特殊情形：[[单位矩阵]]",
      "sources": ["学习记录/线性代数.txt"]
    }
  ]
}
```

ID 以实际 `list` 的输出为准。没有改动的操作可以省略。命令原子更新后端共享数据 `library.json`，网页刷新时通过 `GET /api/library` 读取最新数据并渲染。需要在本地预览时，在项目目录运行 `node serve.cjs` 并访问 `http://127.0.0.1:8765`。笔记文本中的来源关系和命名连线都写在 Markdown 正文里，`sources` 单独记录原文件。

## 浏览器历史笔记

旧版保存在浏览器里的笔记仍显示在相同浏览器、配置文件和打开地址的页面中。共享库的同 ID 版本具有优先级。

当用户这次的入库工作涉及这些历史笔记时，先在原浏览器页面读取它们。若工具有权限运行该页公开的只读方法，可用 `window.knowledgeGalaxy.legacySnapshot()` 获取历史记录，或用 `window.knowledgeGalaxy.snapshot()` 查看网页最终显示的记录。将获准迁入的历史记录作为计划的 `adopt` 数组，可与 `append` 一次提交；同 ID 的共享记录会保留。仅能读取网页时，可以在目录里搜索对应标题。需要合并、但无法读取到历史记录的完整数据时，请用户提供该记录并报告具体缺口。


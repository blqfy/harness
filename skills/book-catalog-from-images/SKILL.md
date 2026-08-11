---
name: book-catalog-from-images
description: Create a book catalog JSON file from images of a table of contents. Use when the user provides photos or screenshots of a book's contents page and asks to generate a structured catalog, directory, or TOC JSON file.
---

# 从图片整理书籍目录 JSON

## 适用场景

用户提供了书籍目录页的图片（照片或截图），希望生成一份结构化的 JSON 目录文件，通常用于与现有参考文件格式保持一致。

## 工作流

### 1. 读取参考文件

如果用户指定了参考 JSON 文件，先读取它，明确以下格式约定：

- 顶层是否为数组
- 每个条目是否包含 `title`、`dest`、`children`
- `dest` 的写法（例如 `[page, "Fit"]`）
- 字段间距、引号风格、换行规则
- 标题中是否保留印刷页码（如 ` /15`）

### 2. 识别目录条目

从图片中提取目录结构：

- 准确识别章、节、子节的编号和标题文字
- 保留原标题中的标点、连接号、希腊字母、特殊符号
- 记录每个条目右侧标注的印刷页码

**如果某处文字识别不清晰**，不要猜测填入；在最终回复中明确列出：

```
以下条目文字识别不够清晰，已按图中显示录入，请人工核对：
- 第 X 章 XXX（图中文字模糊）
- X.X XXX（疑似 OCR 误差）
```

### 3. 页码换算

根据用户给出的换算规则计算 `dest` 中的真实页码：

- 常规条目：真实页码 = 图中印刷页码 + 偏移量
- 特殊条目（如“目录”本身）按用户单独说明处理
- 不要混淆 `title` 中的印刷页码与 `dest` 中的真实页码

如果用户未说明偏移量，先询问再生成。

### 4. 构建 JSON

按照参考文件格式输出：

```json
[ {
  "title" : "目录",
  "dest" : [ 11, "Fit" ]
}, {
  "title" : "第1章 示例章节",
  "dest" : [ 15, "Fit" ],
  "children" : [ {
    "title" : "1.1 示例小节",
    "dest" : [ 15, "Fit" ]
  } ]
} ]
```

- 章节与节之间使用 `children` 嵌套
- `dest` 数组尽量写成单行
- 标题是否带印刷页码后缀遵循参考文件或用户要求

### 5. 验证输出

生成文件后，使用 Python 解析 JSON 确认有效：

```bash
python -c "import json; json.load(open('PATH', encoding='utf-8'))"
```

### 6. 交付与说明

- 告知文件保存路径
- 说明书名假设（如果根据目录内容推断）
- 列出所有识别不清晰的条目供用户核对

## 注意事项

- 不要擅自修改书中原有标题文字，即使怀疑存在排版错误
- 如果用户提供多张图片，按顺序拼接成完整目录
- 如果书名无法从目录推断，应询问用户如何命名 JSON 文件

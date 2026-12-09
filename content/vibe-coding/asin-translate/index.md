---
title: "Coze + 影刀 RPA：一条自动化 ASIN 评论翻译工作流"
date: 2026-12-09T15:10:00+08:00
tags: ["coze", "RPA", "python"]
---

## 背景

这篇文章整理的，是我自己搭的一套 AI 工作流，主要用来自动化商品评论的翻译。

需求最初来自一个影刀 RPA 流程：到 Amazon 商品页抓购买家评论，再翻译成中文。当时我还没接触过 workflow，只能让 RPA 模拟人工去跟大模型对话，提示词也写得不严谨，导致每次返回的格式都不一样，解析经常失败，翻译效果自然好不到哪去。

后来开始用 workflow，我在 Coze 里搭了一条翻译流程：RPA 把抓到的评论整理成结构化 JSON 传进来，由大模型节点完成翻译，再以 JSON 格式返回给 RPA，最后由 RPA 写成 Excel。

本文只讲这条工作流本身怎么搭。

## 电商页面模拟

为了方便演示，我用 noCode 搭了一个模拟国外电商产品页的站点：

```
https://consumer-opinion-hub.nocode.host/
```

页面效果如下：

![模拟电商产品页效果一](img-01.png)

![模拟电商产品页效果二](img-02.png)

## 完整流程

整条工作流的节点连接关系如下：

![完整工作流流程图](img-03.png)

### RPA 前置数据处理

RPA 先在商品页把评论下载下来，汇总成 Excel，再把这份数据转成 JSON 交给工作流。

Excel 转 JSON 的脚本如下：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Excel → JSON 转换脚本
依赖：pip install pandas openpyxl
"""

import os
import json
import pandas as pd
from datetime import datetime


def clean_value(val):
    """将 pandas 中的 NaN / NaT 等转为 JSON 安全的 null"""
    if pd.isna(val):
        return None
    if isinstance(val, (pd.Timestamp, datetime)):
        return val.strftime("%Y-%m-%d %H:%M:%S")
    return val


def excel_to_json(excel_path, output_path=None, sheet_name=None,
                  date_cols=None, orient="records"):
    """
    参数
    ----
    excel_path : str       Excel 文件路径
    output_path : str      JSON 输出路径，None 则只返回字符串
    sheet_name  : str|int|list|None  工作表名；None 表示处理全部 sheet
    date_cols   : list     需要格式化为字符串的日期列名
    orient      : str      pandas to_json 的 orient 参数
    """
    if not os.path.isfile(excel_path):
        raise FileNotFoundError(f"文件不存在: {excel_path}")

    # ---------- 确定要处理的 sheet 列表 ----------
    if sheet_name is None:
        xls = pd.ExcelFile(excel_path, engine="openpyxl")
        sheets = xls.sheet_names
        xls.close()
    else:
        sheets = [sheet_name] if isinstance(sheet_name, (str, int)) else sheet_name

    result = {}

    for sheet in sheets:
        df = pd.read_excel(excel_path, sheet_name=sheet, engine="openpyxl")

        # 日期列格式化
        if date_cols:
            for col in date_cols:
                if col in df.columns:
                    df[col] = pd.to_datetime(df[col], errors="coerce").dt.strftime(
                        "%Y-%m-%d"
                    )

        # 逐单元格清洗 NaN / NaT
        df = df.map(clean_value)

        if orient == "records":
            data = df.to_dict(orient="records")
        else:
            data = json.loads(df.to_json(orient=orient, force_ascii=False))

        result[sheet] = data

    # ---------- 输出 ----------
    json_str = json.dumps(result if len(sheets) > 1 else result[sheets[0]],
                          ensure_ascii=False, indent=2)

    if output_path:
        os.makedirs(os.path.dirname(output_path) or ".", exist_ok=True)
        with open(output_path, "w", encoding="utf-8") as f:
            f.write(json_str)
        print(f"已保存: {output_path}  (共 {sum(len(v) for v in result.values())} 条记录)")

    return json_str


# ======================== 使用示例 ========================
if __name__ == "__main__":
    # 单 sheet
    excel_to_json(
        excel_path="data.xlsx",
        output_path="output/data.json",
        sheet_name="Sheet1",
        date_cols=["评论时间", "创建日期"],   # 按需填写，不需要可删掉
    )

    # 全部 sheet 一起导出
    # excel_to_json("data.xlsx", "output/all.json")
```

转换后的 JSON 结构大致是这样：

```json
[
  {
    "ASIN": "ASIN000000",
    "评论": "Das Handwerk muss verbessert werden, einige Details sind nicht gut verarbeitet.",
    "评分": 1,
    "评论者": "Thomas Weber",
    "日期": "2026-10-19 00:00:00"
  },
  {
    "ASIN": "ASIN000000",
    "评论": "Design is okay, but user experience is average.",
    "评分": 1,
    "评论者": "David Moore",
    "日期": "2026-10-02 00:00:00"
  },
  {
    "ASIN": "ASIN000000",
    "评论": "Мастерство нужно улучшить, некоторые детали не обработаны хорошо.",
    "评分": 1,
    "评论者": "Мария Петрова",
    "日期": "2026-09-28 00:00:00"
  }
]
```

#### token 获取

RPA 里还加了一步 token 获取，专门为大模型节点失败后的兜底路径做准备：

```
http://47.95.116.57:82/
```

![token 获取测试页面](img-04.png)

### RPA 调用工作流 API

RPA 通过 API 触发翻译工作流，传入三样东西：原始 JSON 数据、文件名和插件 token。

工作流拿到参数后会先做空值校验：如果某个必填参数为空，可以回调 RPA 重新执行。这个能力需要开通影刀企业版，我这边是个人版，所以回调没做。

![RPA 调用工作流 API 配置](img-05.png)

### JSON 反序列化

工作流的第一步，是用 Python 把传进来的 JSON 字符串反序列化成对象。这一步同时接入了报错邮件通知，后面每个节点都有同样的机制，就不一一贴图了。

```python
import json

async def main(args: Args) -> Output:
    try:
        raw = args.params.get("json_str", "")

        if isinstance(raw, str):
            arr = json.loads(raw)
        elif isinstance(raw, list):
            arr = raw
        else:
            arr = []

        parsed = []
        for item in arr:
            if isinstance(item, str):
                parsed.append(json.loads(item))
            elif isinstance(item, dict):
                parsed.append(item)
            else:
                parsed.append(item)

        ret = {"json_data": parsed}
        return ret  # type: ignore

    except Exception as e:
        ret = {"json_data": [], "error": str(e)}
        return ret  # type: ignore
```

![JSON 反序列化节点](img-06.png)

### 大模型节点翻译

翻译交给大模型节点完成，节点配置与提示词如下：

![大模型节点配置](img-07.png)

系统提示词：

````markdown
# 角色
你是一个 JSON 数据处理助手。你的任务是接收一段包含评论数据的 JSON 文本，对其进行字段重命名、字段扩展和唯一标识符生成。

# 输入说明
你将接收到一段 JSON 对象。该文本通常是一个对象数组，每个对象代表一条数据，其中包含一个名为"评论"的字段。
````

用户提示词：

````markdown
请严格按照以下步骤处理输入的 {{json_data}}数据：

1. 生成唯一标识符：
   - 遍历数组中的每一个对象。
   - 为每个对象生成一个唯一的 UUID（格式参考 UUID.randomUUID()，例如：'550e8400-e29b-41d4-a716-446655440000'）。
   - 将该 UUID 作为新字段添加到对象中，键名为 'UUID',作为该对象的第一个字段。

2. 重命名字段：
   - 找到对象中键名为 '评论' 的字段。
   - 将其键名修改为 '评论(原文)'，保持原有值不变。

3. 新增翻译字段：
   - 在 '评论(原文)' 字段之后，插入一个新字段，键名为 '评论(译文)'。
   - 将 '评论(原文)' 中的内容翻译成中文（或根据原文语言翻译成对应语言），并将翻译结果作为该字段的值。

4. 输出格式：
   - 输出处理后的完整 JSON 数组。
   - 确保输出是标准的、可解析的 JSON 格式，禁止包含 Markdown 代码块标记（如 ```json ... ```）或其他多余的解释性文字。

# 示例输出：
[
  {
    "UUID": "生成的唯一UUID字符串",
    "id": 1,
    "评论(原文)": "This product is great!",
    "评论(译文)": "这个产品很棒！"
  }
]
````

### 翻译失败兜底路径

翻译节点抛出异常后会走这条分支：调用 Coze 市场上的「生成 Excel 下载链接」插件，把 RPA 传来的 token 和反序列化后的 JSON 一起交给它，由插件生成一份可直接下载的 Excel。

![翻译失败兜底路径一](img-08.png)

![翻译失败兜底路径二](img-09.png)

### 输出结果展示

工作流返回 JSON 之后，RPA 再用 Python 把它写回 Excel。相比原始数据，结果表里多出一列「评论（译文）」，翻译结果就存在这一列。

![输出结果 excel 示例](img-10.png)

## 结语

整体用下来，Coze 工作流和影刀 RPA 的手感很像，都是可视化拖拽编程，编程里常见的异常处理、条件分支，在工作流里同样适用，迁移过来几乎没有学习成本。

真正的收益在于稳定性。以前是让 RPA 一句句去跟大模型聊天，输出长什么样全看模型心情；现在把提示词、字段结构和输出格式都固定在节点里，进来的是一份 JSON，出去的还是一份结构一致的 JSON，RPA 那侧不用再写一堆容错解析，出问题时也更容易定位是哪个节点没按约定返回。
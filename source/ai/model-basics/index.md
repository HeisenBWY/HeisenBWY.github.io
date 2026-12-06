---
title: AI · 模型基础
description: 从分词、Transformer 到输出采样，理解语言模型怎样处理输入并生成回答。
comments: false
aside: false
---

[← AI 专题](/ai/)

从一次文本生成入手。先看文本怎样变成模型的输入，再看模型输出了什么，最后分清模型能力、采样策略与训练阶段各自影响什么。

## 阅读路线

1. **Token 与分词。** 一句话如何被切成 token，为什么字数和 token 数不是一回事？
2. **Transformer 与注意力。** 当前 token 的表示怎样利用前文，因果掩码限制了什么？
3. **逐 token 生成。** 模型给出的下一 token 分数怎样变成输出，贪心选取和采样有什么区别？
4. **预训练与微调。** 模型权重什么时候改变，提示词为什么能改变回答却不等于训练？

## 第一个小实验

选两段长度相近的文本，例如一句中文和一句英文。用同一个 tokenizer 记下切分结果和 token 数，再用另一个 tokenizer 重做一遍。记录 tokenizer 名称与版本，对照同一段文本，避免把某一个模型的切分规律当成通用规则。

可先看 [Hugging Face LLM Course 的 Transformer 入门](https://huggingface.co/learn/llm-course/chapter1/3)。

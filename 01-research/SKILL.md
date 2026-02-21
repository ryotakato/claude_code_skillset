---
name: 01-research
description: |
  This skill should be used when the user asks to "まずは調査して", "リサーチお願い",
  "バグを調べて", "現状分析をして", or needs a technical research for 
  a solution of problem or createtion of new function, application, system
allowed-tools: Read, Write, Bash
---

# Research

問題の修正や、新しい機能やアプリケーションを考えるときに、調査を行います。


## 重要ルール

このスキル内では、プロジェクトのソースなどは実際には修正せず、あくまでも調査・分析に徹する


## ディレクトリとファイルの配置場所

@doc/{タスク内容ディレクトリ}/01_research.md: 調査結果ファイル

{タスク内容ディレクトリ} は、存在しなければ、
頭に001_のように連番を振り、その後は英語で分かりやすい名前をつける



## Workflow


### 1. 調査の実施


指示されたら、調査を始める。
下記を重視する。
- **深く** 調査をする
- **詳細** に調べる
- **複雑さ** を理解する
- **徹底的に** 調査する


### 2. 調査結果の書き込み

調査結果を、調査結果ファイルに書き込む
すでに該当ファイルがある場合は、01_research_02.md などのように被らないようにする。




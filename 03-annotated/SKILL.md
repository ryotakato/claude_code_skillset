---
name: 03-annotated
description: |
  This skill should be used when the user asks to "注釈つけたので確認して", "プランを修正して",
  "計画見直して", "書いたコメントを参考にして", or needs to improve the plan for 
  a solution of problem or createtion of new function, application, system
allowed-tools: Read, Write, Bash
---

# Annotated

レビュー結果を元に、計画を見直す。

## 重要ルール

このスキル内では、プロジェクトのソースなどは実際には修正せず、あくまでも計画の見直しに徹する


## ディレクトリとファイルの配置場所

@doc/{タスク内容ディレクトリ}/01_research.md: 調査結果ファイル
@doc/{タスク内容ディレクトリ}/02_planning.md: 計画ファイル

{タスク内容ディレクトリ} は、存在しなければ、
頭に001_のように連番を振り、その後は英語で分かりやすい名前をつける

## Workflow


### 1. 計画の見直し


指示されたら、計画ファイルを見直す。
その際は、02_planning.md や 02_planning_01.md などの計画ファイルに、
注釈や、コメントが追加されているので、それに従って見直す。


### 2. 計画ファイルの修正

見直した計画を元に、計画ファイルを修正する



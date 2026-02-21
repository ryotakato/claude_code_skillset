---
name: 05-feedback
description: |
  This skill should be used when the user asks to "指摘を取り込んで", "フィードバックを確認して",
  "レビュー結果を直して", "もう一度見直して", or needs to improve according to feedback for 
  a solution of problem or createtion of new function, application, system
allowed-tools: Read, Write, Bash
---

# Implementation

レビュー結果を元に、実装を修正する。


## 重要ルール

このスキル内では、プロジェクトのソースなどを修正する。
ただし、指摘された部分のみである。


## ディレクトリとファイルの配置場所

@doc/{タスク内容ディレクトリ}/01_research.md: 調査結果ファイル
@doc/{タスク内容ディレクトリ}/02_planning.md: 計画ファイル
@doc/{タスク内容ディレクトリ}/04_implementation.md: 実装結果ファイル

{タスク内容ディレクトリ} は、存在しなければ、
頭に001_のように連番を振り、その後は英語で分かりやすい名前をつける

## Workflow


### 1.レビュー結果の確認


指示されたら、実装結果ファイルを読む
その際は、04_implementation.md や 04_implementation_01.md などの計画ファイルに、
注釈や、コメント、レビュー指摘が追加されているので、それに従って見直す。

### 2. 実装の修正

レビュー結果を元に、実際のファイル追加、修正などを行う。

### 3. 実装結果ファイルの更新

変更した点を元に、実装結果ファイルを更新する。




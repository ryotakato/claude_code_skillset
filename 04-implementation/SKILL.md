---
name: 04-implementation
description: |
  This skill should be used when the user asks to "実装して", "プログラミングして",
  "TODOを進めて", "コード修正して", or needs actual implementation for 
  a solution of problem or createtion of new function, application, system
allowed-tools: Read, Write, Bash
---

# Implementation

計画を元に、実装を行う。


## 重要ルール

このスキル内では、プロジェクトのソースなどを実際に修正する。
TODOリストが完了するまで、停止せずに実施を行う。


## ディレクトリとファイルの配置場所

@doc/{タスク内容ディレクトリ}/01_research.md: 調査結果ファイル
@doc/{タスク内容ディレクトリ}/02_planning.md: 計画ファイル
@doc/{タスク内容ディレクトリ}/04_implementation.md: 実装結果ファイル

{タスク内容ディレクトリ} は、存在しなければ、
頭に001_のように連番を振り、その後は英語で分かりやすい名前をつける

## Workflow


### 1. 計画の確認


指示されたら、計画ファイルを読み、やることを明確化する。

### 2. 実装を進める

計画に従い、実際のファイル追加、修正などを行う。


### 3. 実装結果ファイルの書き込み

実際にファイルの追加、削除、修正などを行っている過程で気付いたことなどは、いちいち確認するのではなく、
実装結果ファイルに記載を行う。
また、変更したファイルや新規作成したファイル、削除したファイルなど、すべてのファイル一覧を実装結果ファイルに記載する。

すでに該当ファイルがある場合は、04_implementation_02.md などのように被らないようにする。



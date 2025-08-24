# Jupyter Notebook 実験用テンプレート

このリポジトリは、Jupyter Notebookを使用した実験を効率的に管理するためのテンプレートです。

## 概要

`uv` によるパッケージ管理と `jupytext` によるノートブックのバージョン管理を組み合わせることで、再現性が高く、Gitフレンドリーな開発環境を提供します。
主にVSCode (Cursor) での利用を想定しています。

## 技術スタック

- **Python**: `3.10.12`
  - 多くの機械学習ライブラリで動作実績のある安定したバージョンです。
- **パッケージ管理**: `uv`
- **ノートブック管理**: `jupytext`

## セットアップと使い方
### 0. `uv` によるセットアップ

`uv`を使ってプロジェクトの依存関係を管理しています。
`uv sync` : devに登録されたパッケージも全てインストールします

### 1. `jupytext` による `.ipynb` と `.py` のペアリング

`jupytext` を使うと、Jupyter Notebook (`.ipynb`) とPythonスクリプト (`.py`) を同期できます。これにより、コードの差分をGitで管理しやすくなります。

まず、同期したい `.py` か `.ipynb` ファイルにペアリング情報を設定します。

⚫︎ pyの場合
```bash
uv run jupytext --set-formats ipynb,py:percent notebooks/example_notebook.py 
```

⚫︎ ipynbの場合
```bash
uv run jupytext --set-formats ipynb,py:percent notebooks/exapmle_notebook.ipynb
```


### 2. ファイルの同期

`--set-formats` を実行した後、以下のコマンドでファイルを同期します。

```bash
uv run jupytext --sync ./notebooks/example_notebook.py
```

**重要**:
`--sync` コマンドは、引数で渡したファイルを「正」として、ペアリングされたもう一方のファイルを上書きします。双方向に差分があった場合、マージは行われず、ソースでない方の変更は失われます。

### 3. VSCodeでの自動同期

VSCodeの `tasks.json` を設定することで、同期の手間を減らすことができます. 
(`ctrl + Shift + B`)
(`ctrl + Shift + P` -> `Tasks: Run Task`)

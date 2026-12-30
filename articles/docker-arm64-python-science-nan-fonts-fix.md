---
title: "Apple Silicon DockerでPython科学計算のNaN・フォント崩れを潰す構成"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "applesilicon", "matplotlib", "pytest"]
published: true
---

Apple Silicon の Docker Desktop (`linux/arm64`, `python:3.12-slim`) で Python 科学計算 Web アプリを非 root コンテナ化した際、フォント崩れ・キャッシュ権限エラー・`NaN`/`±Inf` クラッシュを最小差分で解消し、合計 **705件の回帰テスト通過（299 passed / 218 passed / 188 passed・失敗 0件）** を達成しました。
重量級のフルベースイメージへ戻す必要はなく、`fonts-liberation` の追加・`/tmp` 配下へのキャッシュ環境変数固定・数値サニタイズ前処理の 3点だけで、再現性の高い軽量 ARM64 コンテナを維持できます。

## 検証環境とコピペ再現コード

Apple M4 Mac mini（16GB RAM・Docker Desktop for Mac・`linux/arm64`・`python:3.12-slim`）上で、非 root ユーザー（UID 10001）実行を前提に検証しました。

そのままビルドして動作する最小構成の `Dockerfile` は次の通りです。軽量な `slim` イメージを維持したまま、フォント定義とキャッシュ先の書き込み権限を確保しています。

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HOME=/tmp \
    MPLCONFIGDIR=/tmp/matplotlib \
    NUMBA_CACHE_DIR=/tmp/numba

RUN apt-get update && apt-get install -y --no-install-recommends \
      fonts-liberation \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .

RUN useradd --uid 10001 --create-home --shell /usr/sbin/nologin appuser
USER 10001

CMD ["python", "app.py"]
```

続けて、アップロードされた CSV の空行・`±Inf`・`NaN`・数値列への文字列ノイズを安全に除外する前処理ヘルパーです。統計計算やグラフ描画の入口にこの関数を挟むことで、下流処理での `NaN` 伝播や例外停止を防ぎます。

```python
import numpy as np
import pandas as pd


def sanitize_numeric_frame(df: pd.DataFrame, numeric_cols: list[str]) -> pd.DataFrame:
    """空行・±Inf・文字列ノイズを除去して安全な数値DataFrameを返す。"""
    cleaned = df.dropna(how="all").copy()
    for col in numeric_cols:
        cleaned[col] = pd.to_numeric(cleaned[col], errors="coerce")
    cleaned = cleaned.replace([np.inf, -np.inf], np.nan)
    return cleaned.dropna(subset=numeric_cols)
```

## 実際に踏んだエラー・落とし穴と1行回避策

### 1. `python:3.12-slim` で Matplotlib の文字が崩れる・警告が出る

`python:3.12-slim` には既定の TrueType フォントが同梱されていません。そのため Matplotlib で SVG や PNG を描画した際、代替フォントの警告が出力されるだけでなく、文字幅計算が狂って軸ラベルの重なりや文字化け（豆腐）が発生します。フルイメージへ戻す代わりに最小限の `fonts-liberation` だけを導入すると、代替フォント警告とテキスト崩れを 0件に抑えられます。

```dockerfile
# 1行回避策: 最小サイズの fonts-liberation だけを追加する
RUN apt-get update && apt-get install -y --no-install-recommends fonts-liberation && rm -rf /var/lib/apt/lists/*
```

### 2. 非 root (`USER 10001`) 化すると `PermissionError` で起動しない

セキュリティ対策として `USER 10001` へ権限を落とすと、`matplotlib` や `numba` がホーム直下の `.cache` や `.config` へキャッシュを書き出そうとしたタイミングで `PermissionError` が発生し、コンテナ起動直後に停止します。書き込み権限が保証されている `/tmp` 配下へ 3つの環境変数を固定することで、複雑なディレクトリ権限調整を行わずに解決できます。

```dockerfile
# 1行回避策: キャッシュ出力先を書き込み可能な /tmp 配下へ固定する
ENV HOME=/tmp MPLCONFIGDIR=/tmp/matplotlib NUMBA_CACHE_DIR=/tmp/numba
```

### 3. CSV の空行や `Inf` が統計・グラフ描画を `NaN` で止める

表計算ソフト出力の末尾空行や、ゼロ除算由来の `inf` / `-inf` 文字列が 1セルでも混入すると、平均・標準偏差・対数変換などの統計量へ `NaN` が伝播し、回帰計算や箱ひげ図の描画処理が例外で停止します。読み込み直後に `±Inf` を `NaN` へ正規化して全欠損行を除外することで、クラッシュ 0件を維持できます。

```python
# 1行回避策: 読み込み直後に ±Inf を NaN へ正規化して全欠損行を除外する
df = df.replace([np.inf, -np.inf], np.nan).dropna(how="all")
```

## 実測ログの抜粋

ARM64 コンテナ内でフォント解決チェック、キャッシュ書き込み確認、回帰テストスイート（`suite_a`・`suite_b`・`suite_c`）、および `NaN`/`±Inf`・空行ガード検証を通した実測ログ（パス・秘密情報は完全マスク済み）です。

```text
[docker] platform=linux/arm64 base=python:3.12-slim user=10001
[fonts]  fc-match sans-serif -> LiberationSans-Regular.ttf warnings=0
[cache]  MPLCONFIGDIR=/tmp/matplotlib NUMBA_CACHE_DIR=/tmp/numba writable=True
[pytest] suite_a: 299 passed in 14.21s
[pytest] suite_b: 218 passed in 11.08s
[pytest] suite_c: 188 passed in 9.64s
[guard]  nan_inf_crash_count=0 empty_row_failures=0
```

この 3点（`fonts-liberation` の導入・`/tmp` 配下へのキャッシュ固定・`±Inf` と空行のサニタイズ）を `Dockerfile` と前処理ヘルパーのテンプレートに組み込んでおくと、Apple Silicon ローカル検証から本番 Linux コンテナまで同一構成で安定稼働させられます。

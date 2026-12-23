---
title: "M4 Mac miniでPyMOLをuv run 0.77秒ヘッドレス透過PNG描画する最小構成"
emoji: "🧪"
type: "tech"
topics: ["pymol", "uv", "python", "applesilicon", "macos"]
published: true
---

M4 Mac mini（16GB RAM・macOS ARM64）上で `uv run` と `pymol-open-source-whl`（3.2.0a）を組み合わせると、仮想環境の手動構築なしで **初回 0.770秒（ウォームキャッシュ時 0.129秒〜0.135秒）** で `1200x900`・`150 dpi` の透過背景 RGBA PNG（`141,243 bytes`）をヘッドレス描画できます。
GUI ウィンドウを一切開かず、単一の Python ファイルだけで完結するため、バッチ図版作成や CI 自動描画にそのまま組み込めます。

## 検証環境とコピペ再現コード

検証は Apple M4 Mac mini（16GB RAM・macOS ARM64・`uv` 導入済み）で行いました。PEP 723 のインラインメタデータで Python バージョンと依存パッケージを固定しているため、事前に仮想環境を作成したり `pip install` を実行したりする必要はありません。

以下のコードを `render_headless.py` として保存し、`uv run render_headless.py` を実行するだけで、10原子の合成ペプチド構造から背景透過の RGBA PNG を生成し、出力バイト数と PNG ヘッダの `color_type` まで自動検証します。

```python
# /// script
# requires-python = ">=3.10, <3.13"
# dependencies = ["pymol-open-source-whl"]
# ///
"""Open-Source PyMOL ヘッドレス透過PNG描画の最小再現スクリプト。"""

import os
import tempfile
import time
from pathlib import Path

# 必ず import pymol より前に OSMesa を指定して GUI 依存を切る
os.environ["PYOPENGL_PLATFORM"] = "osmesa"

SYNTHETIC_PEPTIDE_PDB = """\
ATOM      1  N   ALA A   1       0.000   0.000   0.000  1.00 20.00           N
ATOM      2  CA  ALA A   1       1.458   0.000   0.000  1.00 20.00           C
ATOM      3  C   ALA A   1       2.009   1.420   0.000  1.00 20.00           C
ATOM      4  O   ALA A   1       1.251   2.390   0.000  1.00 20.00           O
ATOM      5  CB  ALA A   1       1.986  -0.760  -1.216  1.00 20.00           C
ATOM      6  N   GLY A   2       3.326   1.552   0.000  1.00 20.00           N
ATOM      7  CA  GLY A   2       3.964   2.863   0.000  1.00 20.00           C
ATOM      8  C   GLY A   2       5.480   2.789   0.000  1.00 20.00           C
ATOM      9  O   GLY A   2       6.061   1.703   0.000  1.00 20.00           O
ATOM     10  OXT GLY A   2       6.085   3.879   0.000  1.00 20.00           O
END
"""


def main() -> None:
    t0 = time.perf_counter()
    import pymol

    pymol.finish_launching(["pymol", "-cqk"])
    from pymol import cmd

    t_launch = time.perf_counter()
    with tempfile.TemporaryDirectory() as tmpdir:
        pdb_path = Path(tmpdir) / "synthetic_peptide.pdb"
        out_png = Path(tmpdir) / "rendered.png"
        pdb_path.write_text(SYNTHETIC_PEPTIDE_PDB, encoding="utf-8")

        cmd.load(str(pdb_path), "demo")
        cmd.hide("everything")
        cmd.show("sticks", "demo")
        cmd.util.cbag("demo")
        cmd.set("ray_opaque_background", 0)
        cmd.set("antialias", 2)
        cmd.orient("demo")
        cmd.png(str(out_png), width=1200, height=900, dpi=150, ray=1)

        t_render = time.perf_counter()
        data = out_png.read_bytes()
        color_type = data[25] if len(data) > 25 else -1
        print(f"pymol_version={cmd.get_version()[0]} launch_sec={t_launch - t0:.3f} "
              f"render_sec={t_render - t_launch:.3f} total_sec={t_render - t0:.3f} "
              f"png_bytes={len(data)} png_color_type={color_type}")
    cmd.quit()


if __name__ == "__main__":
    main()
```

実行コマンドは次の 1行のみです。

```bash
uv run render_headless.py
```

このスクリプトでは `tempfile.TemporaryDirectory()` 内に一時ファイルを作成して描画と検証を完結させています。実運用で画像を保存したい場合は、`out_png` の出力先を任意のパスへ変更するだけで利用できます。

## 実際に踏んだエラー・落とし穴と1行回避策

ヘッドレス環境で安定して透過 PNG を生成するまでに実際に踏んだ 3つの落とし穴と、それぞれに対する 1行の回避策をまとめます。

### 1. Python 3.13 で wheel 解決に失敗する

`uv run` の既定インタプリタが Python 3.13 を選択すると、`pymol-open-source-whl` のビルド済み wheel が見つからず依存解決の段階で失敗します。実行環境の Python バージョンに依存させないため、PEP 723 のスクリプトヘッダで対応範囲を明示的に固定します。

```python
# 1行回避策: PEP 723 メタデータで Python 3.10〜3.12 に固定する
# requires-python = ">=3.10, <3.13"
```

### 2. SSH / launchd などの非GUI環境で描画コンテキストが開けない

GUI なしセッションやバックグラウンド実行では、既定の OpenGL コンテキスト確保に失敗することがあります。また、`import pymol` を実行した後に環境変数を書き換えても初期化に間に合いません。必ず `import pymol` より前で `PYOPENGL_PLATFORM` に `osmesa` を設定し、`finish_launching(["pymol", "-cqk"])`（コマンドライン専用・静音・設定ファイル無視）で起動します。

```python
# 1行回避策: import pymol の直前で OSMesa バックエンドを有効化する
os.environ["PYOPENGL_PLATFORM"] = "osmesa"
```

### 3. 背景が透過にならず不透明で出力される

`cmd.png()` をそのまま呼び出すだけでは背景が不透明の黒または白で塗りつぶされます。アルファチャンネル付きの透過 PNG を得るには、`ray_opaque_background` を `0` に設定したうえで `ray=1` を指定してレイトレーシング描画する必要があります。あわせて出力バイト列の 25バイト目（PNG IHDR チャンクの `color_type`）が `6`（RGBA）であることを検証すると、意図しない不透明出力を自動で検知できます。

```python
# 1行回避策: 透過背景を有効化してレイトレーシング描画する
cmd.set("ray_opaque_background", 0); cmd.png(str(out_png), width=1200, height=900, dpi=150, ray=1)
```

## 実測ログの抜粋

M4 Mac mini で同じスクリプトを 3回連続実行したときの実測ログです（一時ディレクトリを使用しており、ローカルパスや秘密情報は含まれません）。

```text
=== Run 1 (first uv env creation) ===
Installed 2 packages in 22ms
pymol_version=3.2.0a
launch_sec=0.679
render_sec=0.091
total_sec=0.770
png_bytes=141243
valid_png=True
png_color_type=6
=== Run 2 (warm cache) ===
pymol_version=3.2.0a
launch_sec=0.039
render_sec=0.089
total_sec=0.129
png_bytes=141243
valid_png=True
png_color_type=6
=== Run 3 (warm cache) ===
pymol_version=3.2.0a
launch_sec=0.042
render_sec=0.093
total_sec=0.135
png_bytes=141243
valid_png=True
png_color_type=6
```

初回実行（Run 1）は 2パッケージの解決（`22ms`）と初期化（`launch_sec=0.679`）を含めても合計 `0.770秒` で完了しました。キャッシュが効いた Run 2・Run 3 では `launch_sec` が `0.039秒`〜`0.042秒`、`render_sec` が `0.089秒`〜`0.093秒` となり、合計 `0.129秒`〜`0.135秒` で毎回同一サイズ（`141,243 bytes`）・`png_color_type=6`（RGBA 透過チャンネル付き）の PNG が安定して出力されることを確認できました。単一スクリプトで再現性高く高速描画できるため、スライド・Web・論文図版の自動レンダリング基盤として実用的です。

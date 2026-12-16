---
title: "M4 Mac miniでScience系56スキルと医療AI16スキルの動作境界を実測"
emoji: "🔬"
type: "tech"
topics: ["applesilicon", "python", "ai", "benchmark", "macos"]
published: true
---

M4 Mac mini（16GB）で Google Antigravity 公式 Science プラグイン全56本と NVIDIA MedTech の Medical AI Skills 全16本を静的監査・実測した結果、Science 系は **47本（83.9%）が APIキー不要・追加課金 0円**でそのまま動作し、公開データの4段連鎖も **11.42秒** で完走しました。
一方、NVIDIA 側16スキルのソースコード内では Apple MPS（`torch.backends.mps`）参照が **0箇所** であり、M4 Mac mini の CPU のみで完走する領域と NVIDIA CUDA GPU 必須の領域が明確に分かれました。
なお、本記事のベンチマークは 100% 公開データのみを用いた研究用途（Research Use Only / RUO）の検証であり、臨床診断や医療判断を目的としたものではありません。

## 検証環境とコピペ再現コード

検証環境は Apple M4 Mac mini（ユニファイドメモリ 16GB・macOS ARM64・Python 3.12・NVIDIA CUDA GPU なし）です。Science プラグイン全56本の認証要件（APIキー不要 47本・外部APIキーまたは認証必須 9本）と公開 REST API の疎通、および NVIDIA Medical AI Skills（`skills/` 16本＋`verifiers/` 11本、`skill_manifest.yaml` による入出力契約と品質検証ゲート構成）のバックエンド依存を同一環境で計測しました。

以下の Python スクリプトを `audit_boundary.py` として保存して実行すると、macOS と Linux の差異を吸収した最大 RSS（MB）計測、明示的 `User-Agent` 付きでの公開 API 応答時間計測、およびスキル配下の CUDA / Apple MPS 参照箇所の静的カウントをそのまま再現できます。

```python
import os
import resource
import subprocess
import sys
import time
import urllib.request


def current_rss_mb() -> float:
    """macOS (bytes) と Linux (KB) の差異を吸収して最大RSS(MB)を返す。"""
    raw = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss
    divisor = (1024 * 1024) if sys.platform == "darwin" else 1024
    return round(raw / divisor, 2)


def check_public_api(url: str) -> tuple[int, float]:
    """明示的 User-Agent を付与して公開RESTエンドポイントの応答時間を計測する。"""
    req = urllib.request.Request(
        url,
        headers={"User-Agent": "research-benchmark/1.0 (RUO; public-data-only)"},
    )
    t0 = time.perf_counter()
    with urllib.request.urlopen(req, timeout=15) as resp:
        _ = resp.read(2048)
        return resp.status, round(time.perf_counter() - t0, 3)


def audit_device_backends(skills_dir: str) -> dict[str, int]:
    """スキル配下の CUDA / Apple MPS 参照箇所を静的カウントする。"""
    counts = {}
    for key, pattern in (
        ("cuda", r"torch\.cuda|device=.*cuda"),
        ("mps", r"backends\.mps|device=.*mps"),
    ):
        proc = subprocess.run(
            ["rg", "-c", pattern, skills_dir],
            capture_output=True,
            text=True,
            check=False,
        )
        counts[key] = sum(
            int(line.split(":")[-1]) for line in proc.stdout.splitlines() if ":" in line
        )
    return counts


if __name__ == "__main__":
    status, elapsed = check_public_api("https://api.openalex.org/works?per-page=1")
    print(f"api_status={status} elapsed_sec={elapsed} rss_mb={current_rss_mb()}")
    target_dir = os.environ.get("SKILLS_DIR", "./skills")
    if os.path.isdir(target_dir):
        print("backend_refs=", audit_device_backends(target_dir))
```

実行コマンドは次の 1行です（`SKILLS_DIR` は手元のクローン先ディレクトリに合わせて指定してください）。

```bash
SKILLS_DIR=./medical-AI-skills-dev/skills python3 audit_boundary.py
```

## 実際に踏んだエラー・落とし穴と1行回避策

M4 Mac mini 上での実測では、再現性の高い 3つの落とし穴を踏みました。いずれも 1行の修正または事前チェックで確実に回避できます。

### 1. 空または既定の User-Agent で HTTP 403 Forbidden

公開科学データベースの REST API に対して、空の `User-Agent` や Python 標準の `urllib` 既定ヘッダのままリクエストを送ると、bot 扱いとなり `HTTP 403 Forbidden` で弾かれました。リクエスト生成時に研究用途・識別子を明記した `User-Agent` ヘッダを必ず付与します。

```python
# 1行回避策: 明示的な User-Agent ヘッダを付与する
req = urllib.request.Request(url, headers={"User-Agent": "research-benchmark/1.0 (RUO)"})
```

### 2. macOS の `ru_maxrss` が bytes 返却でメモリ消費が 1,024倍に水増し表示

`resource.getrusage(resource.RUSAGE_SELF).ru_maxrss` は Linux では KB 単位ですが、macOS（darwin）では bytes 単位を返します。Linux 向けの定番どおり `/ 1024` で MB 換算したまま計測すると、軽量な処理でもメモリ消費が 1,024倍に水増し表示されます。

```python
# 1行回避策: sys.platform == 'darwin' のときだけ 1024 * 1024 で割る
rss_mb = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss / (1024 * 1024 if sys.platform == "darwin" else 1024)
```

### 3. Apple Silicon (M4) で深層学習セグメンテーションが CUDA 未検出で失敗

NVIDIA Medical AI Skills（`skills/` 16本＋`verifiers/` 11本）は `skill_manifest.yaml` による入出力契約と品質検証ゲートを備えています。しかし全16スキルの静的監査では `torch.backends.mps` 参照が 0箇所であり、345構造セグメンテーションや合成CT/MR生成モデルは NVIDIA CUDA GPU 必須でした。M4 Mac mini（16GB・CPUのみ）でそのまま完走したのは合成32スライス CT DICOM の前処理と検証器までです。実行前にバックエンド要件を静的判定しておくと無駄な起動失敗を防げます。

```bash
# 1行回避策: 実行前にバックエンド要件を静的判定する
rg -n 'cuda|mps' ./medical-AI-skills-dev/skills || true
```

## 実測ログの抜粋

環境固有のパスや認証情報を完全にマスクした実測ログの抜粋です。公開110残基前駆体データ（Swiss-Prot 査読済公開エントリ）に対する4段連鎖（配列取得 0.87s → 立体構造取得 3.43s → 発現・パスウェイ確認 3.00s → 文献照合 4.12s）は合計 11.42秒・最大 RSS 84.6MB で完走しました。

```text
[env] host=mac-mini-m4 ram_gb=16 cuda=unavailable mps=available mode=RUO
[science-plugins] total=56 no_key_zero_cost=47 (83.9%) external_key_required=9
[chain-step-1] public_entry_fetch     status=200 elapsed=0.87s
[chain-step-2] structure_fetch        status=200 elapsed=3.43s
[chain-step-3] expression_pathway     status=200 elapsed=3.00s
[chain-step-4] literature_crossref    status=200 elapsed=4.12s
[chain-total]  steps=4                ok=4/4     elapsed=11.42s rss_mb=84.6
[medical-skills] skills=16 verifiers=11 manifest=skill_manifest.yaml
[backend-audit]  cuda_refs=detected mps_refs=0 local_cpu_verified=dicom_preprocess_32slices
```

今回の実測から、M4 Mac mini（16GB）単体では公開 API 中心の Science スキル 47本と合成32スライス CT DICOM 前処理・検証器を追加課金 0円で安定稼働させ、345構造セグメンテーションや合成CT/MRモデルなどの CUDA 必須推論だけを NVIDIA GPU 側へ分離する構成が現実的な動作境界と確認できました。

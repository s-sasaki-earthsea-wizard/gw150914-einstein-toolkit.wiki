# 解像度差を吸収する N=16 vs N=28 比較手法

本ページは、本プロジェクトで自前 N=16 シミュレーションと公式 N=28 reference
(Zenodo 10.5281/zenodo.155394) を比較する際に直面する **解像度差をどう
扱うか** を、非専門家にもたどれるように解説する。

詳細仕様 (pass 閾値の根拠、JSON スキーマ等) は repo 内
[`docs/comparison_method_n16_vs_n28.md`](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/docs/comparison_method_n16_vs_n28.md)
を参照。本ページは概念中心のサマリ。

---

## 1. なぜ「解像度差」が問題になるか

数値相対論シミュレーションは時空を有限の格子点で離散化する。
本プロジェクトでは公式の N=28 (空間刻み h₀ = 1.224 M) に対し、
16 コア環境制約から **N=16 (h₀ = 2.143 M, 1.75 倍粗い)** を採用した
([Phase 3b-i メモ参照](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/CLAUDE.md#phase-3b-i-メモ-n28-feasibility-実測))。

→ 同じ初期データ・同じ rpar 構造で走らせても、**N=16 の数値解は
N=28 の数値解とは厳密には一致しない**。

ただし両者とも **同じ物理 (GW150914 の連星 BH 合体)** を解いているはず
なので、定性的・準定量的には一致するはず。

## 2. なぜ古典的 convergence test を採らないか

数値相対論の標準的な検証は、**3 つの解像度で同じ run を取り、
収束次数 p を Richardson extrapolation で求める** こと。これにより
"格子刻み h を 0 にした極限値" を見積もれる。

しかし:
- 本プロジェクトは 16 コア環境で 1 解像度 (N=16, Stage A) でも数時間〜数日かかる
- 教育目的: 公式 GW150914 を「試しに動かしてみる」のが主眼

→ 3 解像度 convergence は予算外。代わりに **N=28 reference を "正解" と
仮定し、N=16 がそれにどれだけ近いかを weak validation する**。

これは「N=16 が N=28 と一致する精度がある」と主張するものではなく、
「N=16 の物理が壊れていない (定性的に正しい方向に進んでいる)」ことの
sanity check に位置づけられる。

## 3. 比較 3 層の戦略

### (a) 時系列重ね描き — 定性確認

同じ cctk_time 軸で N=16 と N=28 を **同じプロットに重ねる**。
軌道分離 D(t)、ホライズン質量 m(t)、ψ4 波形などを並べることで、
**目視で**「同じ物理を辿っているか」を見る。

| 図 | 期待する見え方 |
| --- | --- |
| D(t) | 両方とも単調減少、N=16 はやや進行が早いか遅いかでズレる |
| ψ4₂₂(t) | 両方とも振動波形、振幅は N=16 で 30–50% 程度小さい可能性 |

数値判定はせず、**プロットを目視して go/no-go の感覚を得る**段階。

### (b) スナップショット pass/fail — 数値判定

t = 100 M 時点の 11 個の指標 (D, φ, m_irr×2, M_h×2, χ×2, ψ4 phase/amp)
を N=28 reference と比較し、**閾値内/外で OK/NG** を機械的に判定する。

閾値の例:
- 質量・スピン: ±0.5% / ±0.005 (物理的にほぼ保存される量)
- 軌道: ±10% (解像度差で軌道がやや早く/遅く進む)
- ψ4 振幅: ±50% (暫定。Stage A 実測後に再チューニング)

これは Stage A の **主判定**。

### (c) 自己整合 (self-consistency) — Zenodo 比較不可項目

Zenodo データに **Hamiltonian / Momentum constraint norm 出力がない**
ことが判明 ([Issue #4 タスク A2](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4))。
これらの量は N=16 自前 run の中でドリフトしないこと (= 単一 run 内で
時間方向に発散しないこと) を確認する。

| 項目 | pass 判定 |
| --- | --- |
| Hamiltonian L2 norm | 0–100 M で発散していない |
| m_irreducible drift | max - min < 1% |
| χ drift | max - min < 0.01 |

> 2026-12-16 時点で、Hamiltonian / momentum constraint の評価はまだ実装していない。
> 通し run の出力には constraint の norm (`ml_admconstraints-ml_ham.norm2.asc` など) があるので、[Issue #32](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/32) で扱う。
> Stage C では、merger 後の 50–500 M で M_f と χ_f が動かないこと (ドリフト) を自己整合の検査にしている (下の 6 節)。

## 4. ψ4 retarded time の罠

ψ4 (Weyl scalar Ψ₄、外向き重力波放射の指標) は半径 r で抽出される。
**初期データから放出された波が r に届くのに t ≈ r かかる**
(M=1, c=1 自然単位)。

| 抽出半径 [M] | t = 100 M 時点での状況 |
| ---: | --- |
| 100 | ぎりぎり到達 (波が見える) |
| 115, 136, 167, 214 | **未到達** — 振幅は桁落ちでほぼゼロ |
| 300, 500 | 同上 — 単なるゲージモード残差 |

→ Stage A 比較は **r = 100 M (因果的に届く最近接 sphere)** を主とする。

複数半径で波形を比較する場合は **retarded time** `t_ret = t - r` で
揃えると同じ波として重なる。

Stage C では、r = 100 M の ψ4 ピーク時刻を、それぞれの run の merger 時刻からの経過時間で比べた。
N=16 は 113.72 M、N=28 は 113.99 M で、差は −0.28 M だった。
merger 時刻そのものは N=16 のほうが 26.4 M (+2.94%) 遅いが、merger から測ると波の到着はほぼ一致する。
LIGO 比較 (Phase 6) では、r = 500 M の strain を遅延時間 `t − r_*` (r_* は tortoise 座標) に直している ([LIGO 観測データとの比較](LIGO-Comparison-Phase6))。

## 5. 振幅閾値が「暫定」な理由

ψ4 は時空の 4 階微分を含む量で、解像度差の影響を最も受けやすい。
1.75 倍粗くなると振幅誤差は理論上 1.75⁴ ≈ 9 倍まで膨らみうるが、
AMR + 多重パッチの実効 convergence order は理論値より下がる。

→ Stage A pass 基準では振幅 ±50% を「暫定」として記録だけし、
**overall_pass の判定対象に含めない** 設計とする。Stage A 完走後、
実 N=16 振幅を見て Stage B/C 用に再チューニングする。

Stage C では、ψ4 のピーク振幅 (r = 100 M) を ±10% の閾値で本判定に入れた。
N=16 は N=28 より 1.79% 小さいだけで、上の見積もり (最大 9 倍) よりずっと小さい差だった。
AMR が merger の近くに細かい格子を集めているためとみているが、収束次数は測っていない。

## 6. 結果 (Stage C と N=16 通し run)

Stage A (100 M)、Stage B (1000 M)、Stage C (1700 M) の順に段階的に比べ、どの段階も overall_pass = True だった。
下の表は、N=16 の通し run (0 → 1700 M を 1 回の起動で計算、2026-12-15 完走) を Stage C の基準で比べた結果。
stage 分割 run と同じ値になった (軌道数だけは、通し run で t = 0 から数えられるようになった)。

| 検査 | N=16 | N=28 (Zenodo) | 差 | 閾値 | 判定 |
| --- | ---: | ---: | ---: | ---: | :---: |
| merger 時刻 (共通ホライズンの初検出) | 925.145 M | 898.712 M | +2.94% | ±5% | ✓ |
| 最終質量 M_f | 0.9518 | 0.9527 | −0.10% | ±2% | ✓ |
| 最終スピン χ_f | 0.6930 | 0.6877 | +0.0054 | ±0.02 | ✓ |
| 軌道数 (t = 0 から) | 6.26 | 6.12 | +0.15 | ±0.5 | ✓ |
| ψ4 ピーク振幅 (r = 100 M) | 7.21e-4 | 7.34e-4 | −1.79% | ±10% | ✓ |
| ψ4 ピーク時刻 (merger から) | 113.72 M | 113.99 M | −0.28 M | ±20 M | ✓ |

自己整合 (merger 後 50–500 M、467 標本): M_f のドリフト 0.0038% (閾値 1%)、χ_f のドリフト 0.00049 (閾値 0.05)。
公式ギャラリーの値 (軌道数 6、merger まで 899 M、M_f = 0.95、χ_f = 0.69) と比べても、N=16 は merger が 26 M 遅いほかはよく合う。

- merger の +2.94% の遅れは、粗い格子では数値散逸が大きく、放射反作用を小さめに見積もるためとみている。確かめてはいない。
- ringdown 後 (1200–1700 M) の |ψ4₂₂| は両解像度とも減衰が止まり、ある水準のまわりで揺れる。その水準は N=16 が N=28 の 6–11 倍。

数値の出典: CLAUDE.md の [Phase 4 メモ](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/CLAUDE.md#phase-4-メモ-stage-a--stage-b--stage-c-比較-issue-4) と [Phase 6 メモ](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/CLAUDE.md#phase-6-メモ-ligo-観測データとの比較-issue-27)。
通し run の値は、2026-12-16 に `compare_stage_c` を commit `7669845` (PR #35 のブランチ) で実行して確かめた。

## 7. 関連リンク

- 仕様 (pass 閾値の数値、JSON スキーマ): [docs/comparison_method_n16_vs_n28.md](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/docs/comparison_method_n16_vs_n28.md)
- N=16 grid 改変の経緯: [Issue #9](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9), Phase 3b-ii メモ
- Phase 4 全体: [Issue #4](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4)
- 観測データとの比較: [LIGO 観測データとの比較 (Phase 6)](LIGO-Comparison-Phase6)
- 用語集: [Numerical Relativity](Glossary-Numerical-Relativity), [プロジェクト固有](Glossary-Project-Specific)

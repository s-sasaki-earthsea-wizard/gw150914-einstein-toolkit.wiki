# 解像度差を吸収する N=16 vs N=28 比較手法

本ページは、本プロジェクトで自前 N=16 シミュレーションと公式 N=28 reference
(Zenodo 10.5281/zenodo.155394) を比較する際に直面する **解像度差をどう
扱うか** を、非専門家にもたどれるように解説する。

詳細仕様 (pass 閾値の根拠、JSON スキーマ等) は repo 内
[`docs/comparison_method_n16_vs_n28.md`](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/docs/comparison_method_n16_vs_n28.md)
を参照。本ページは概念中心のサマリ。

---

## 1. なぜ「解像度差」が問題になるか

数値相対論シミュレーションは時空を有限の格子点で離散化する。
本プロジェクトでは公式の N=28 (空間刻み h₀ = 1.224 M) に対し、
16 コア環境制約から **N=16 (h₀ = 2.143 M, 1.75 倍粗い)** を採用した
([Phase 3b-i メモ参照](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/CLAUDE.md))。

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
揃えると同じ波として重なる (Stage B/C で実装予定)。

## 5. 振幅閾値が「暫定」な理由

ψ4 は時空の 4 階微分を含む量で、解像度差の影響を最も受けやすい。
1.75 倍粗くなると振幅誤差は理論上 1.75⁴ ≈ 9 倍まで膨らみうるが、
AMR + 多重パッチの実効 convergence order は理論値より下がる。

→ Stage A pass 基準では振幅 ±50% を「暫定」として記録だけし、
**overall_pass の判定対象に含めない** 設計とする。Stage A 完走後、
実 N=16 振幅を見て Stage B/C 用に再チューニングする。

## 6. 関連リンク

- 仕様 (pass 閾値の数値、JSON スキーマ): [docs/comparison_method_n16_vs_n28.md](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/docs/comparison_method_n16_vs_n28.md)
- N=16 grid 改変の経緯: [Issue #9](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9), Phase 3b-ii メモ
- Phase 4 全体: [Issue #4](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4)
- 用語集: [Numerical Relativity](Glossary-Numerical-Relativity), [プロジェクト固有](Glossary-Project-Specific)

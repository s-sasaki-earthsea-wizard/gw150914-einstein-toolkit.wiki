# GW150914 Einstein Toolkit Wiki

本Wikiは、本プロジェクト [gw150914-einstein-toolkit](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit)
を進める上で登場する **数値相対論** および **計算機アーキテクチャ** に関する重要概念を、
非専門家でも辿れるように整理した用語集である。

各用語は以下の3段構成で記述する:

1. **定義** — 一般的な意味（教科書レベルの最小限）
2. **本プロジェクトでの登場場面** — どの Phase / どのファイルで関わるか
3. **参照** — セッションノート / Issue / コードへのリンク

---

## 用語集カテゴリ

### [📐 数値相対論 (Numerical Relativity)](Glossary-Numerical-Relativity)

ADM 形式、BSSN、TwoPunctures、AMR、Apparent Horizon、Multipole 抽出など、
重力波シミュレーションの物理・数学的基礎を扱う用語。

### [🧱 Einstein Toolkit インフラ](Glossary-Einstein-Toolkit)

Cactus / Thorn / SimFactory / Carpet / parameter file (rpar/par) /
checkpoint / Kuibit など、ET 固有のソフトウェア用語。

### [⚙️ 計算機アーキテクチャ・並列計算](Glossary-Computer-Architecture)

MPI（MPICH vs Open MPI）、OpenMP、HDF5 ファイルロック、Docker、
NUMA、メモリ階層、ABI 互換性など、計算環境側の用語。

### [📌 本プロジェクト固有](Glossary-Project-Specific)

N=28 grid 制約、Phase 3a/3b/3c 分割、qc0-mclachlan smoke、
GW150914 物理パラメータなど、本リポジトリに固有の事情。

---

## 結果のまとめ

| ページ | 内容 |
| --- | --- |
| [N=16 vs N=28 比較手法 (6 節 結果)](Resolution-Comparison-N16-vs-N28#6-結果-stage-c-と-n16-通し-run) | 解像度を落とした N=16 が、公式 N=28 とどこまで合ったか (Stage C、通し run) |
| [LIGO 観測データとの比較 (Phase 6)](LIGO-Comparison-Phase6) | パラメータと波形を LIGO の観測と比べた結果、H1 と L1 の到着時刻の差 |

---

## クイックリファレンス

| 知っておくと最初の罠を避けられる項目 | カテゴリ |
| --- | --- |
| `OMP_NUM_THREADS` を必ず明示せよ | [計算機アーキテクチャ](Glossary-Computer-Architecture#openmp--omp_num_threads) |
| MPICH と Open MPI を混在させない | [計算機アーキテクチャ](Glossary-Computer-Architecture#mpi-mpich-vs-open-mpi) |
| HDF5 1.10.4 の checkpoint POSIX lock 衝突 | [独立ページ: HDF5 checkpoint POSIX lock 問題](HDF5-Checkpoint-POSIX-Lock-Issue) |
| rpar の `@N@` プレースホルダと N=28 前提の grid | [Einstein Toolkit](Glossary-Einstein-Toolkit#rpar-vs-par) / [プロジェクト固有](Glossary-Project-Specific#n28-grid-constraint) |
| Cactus の Formaline thorn が空 git identity で死ぬ | [Einstein Toolkit](Glossary-Einstein-Toolkit#formaline) |
| 解像度差 (N=16 vs N=28) の比較戦略 | [独立ページ: N=16 vs N=28 比較手法](Resolution-Comparison-N16-vs-N28) |
| 比較検証 11 指標の物理的意味 (D, φ, m_irr, M_h, χ, ψ4...) | [独立ページ: Stage A 比較検証パラメータの物理的意味](Validation-Parameters-Physics) |
| 振幅はフィットで合わせている (予言ではない) | [独立ページ: LIGO 観測データとの比較](LIGO-Comparison-Phase6#3-振幅は予言ではなくフィット) |

---

## 参考資料

- [公式 GW150914 ギャラリー](https://einsteintoolkit.org/gallery/bbh/index.html)
- 本リポジトリの [`docs/Binary Black Hole.pdf`](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/docs/Binary%20Black%20Hole.pdf) (gitignore対象)
- セッションノート: リポジトリ内 `.claude-notes/` (gitignore対象、ローカル保管)

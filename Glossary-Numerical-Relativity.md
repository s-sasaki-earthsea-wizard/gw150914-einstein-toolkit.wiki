# 用語集: 数値相対論 (Numerical Relativity)

[← Home に戻る](Home)

本ページでは、Einstein Toolkit で連星ブラックホール合体 (BBH) を解く際に
登場する **物理・数学的概念** をまとめる。各用語の最後に、本プロジェクトでの
登場場面を付記する。

---

## ADM 形式 (ADM formalism)

**定義**: 一般相対性理論の Einstein 方程式を「3次元空間 + 時間」の **3+1 分解**
で書き直した定式化。Arnowitt–Deser–Misner の頭文字。動的変数は

- 3次元計量 $\gamma_{ij}$（空間の幾何）
- 外的曲率 $K_{ij}$（時間方向の "速度"）

の組であり、時間発展は **lapse** $\alpha$ と **shift** $\beta^i$ を gauge として選んで決まる。

**本プロジェクトでの登場場面**:
- ET の `ADMBase` thorn が ADM 変数の格納と相互変換を担う
- 出力 `admbase-curv.h5` は外的曲率 $K_{ij}$ を含む（Phase 3a の qc0 smoke で生成）
- ADM 形式は数値的に不安定な性質があるため、実際の進化には後述の **BSSN** を使う

---

## BSSN 形式 (BSSN formulation)

**定義**: ADM を数値計算向けに変形した **Baumgarte–Shapiro–Shibata–Nakamura** 形式。
共形分解と補助変数の導入により、長時間進化で生じる constraint violation を抑える。

**本プロジェクトでの登場場面**:
- `McLachlan` (Kranc 自動生成コード) の中核 thorn `ML_BSSN` が BSSN 進化方程式を実装
- GW150914 / qc0-mclachlan の双方とも BSSN で時空進化させる
- メモリ消費の主因: 25 個の grid function × 3 timelevel × 全 AMR level
  ([Phase 3b 申し送り](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9))

---

## TwoPunctures (連星 BH 初期データ)

**定義**: Einstein 方程式の **拘束方程式** を、2 つの "puncture" (特異点を解析的に
切り出した点) を持つ初期データとして spectral 法で解くアルゴリズム
(Ansorg, Brügmann, Tichy 2004)。連星 BH の initial data 標準解。

**本プロジェクトでの登場場面**:
- ET の `TwoPunctures` thorn として実装
- N=28 GW150914 で **約 6 分**（np=1 OMP=16）、qc0 smoke で TwoPunctures 22 分（np=8 OMP=2）
- メモリピークは TwoPunctures **後半の補間 + 初期解析出力** で 43 GiB に達する
- 入力パラメータ: `par_b` (分離の半分), `par_m_plus/minus` (質量), `par_S/P_plus/minus` (スピン/運動量)

---

## Adaptive Mesh Refinement (AMR) / Carpet

**定義**: 関心領域（BH 周辺、波形抽出半径など）を細かい格子で、外側を粗い格子で
解く手法。Einstein Toolkit では **Carpet** が AMR ドライバを提供する。

**本プロジェクトでの登場場面**:
- `Carpet` thorn が全 grid 管理を担う
- `CarpetRegrid2` が AMR 領域の動的再構成
- Refinement Level (rl) は `0` (粗い基底格子) から `maxrls-1` までの階層
- GW150914 rpar は `maxrls = 9` 固定 (= rl 0〜8)

### 関連用語: Carpet buffer zones

各 refinement level の境界に置かれる **5 cells** 厚のバッファ領域。
親 level からの interpolate と進化時間ステップの整合性確保に使う。

**本プロジェクトでの罠**: N を下げると基底解像度 h0 が大きくなり、buffer zone が
**物理単位で拡大** → refinement level 1 box が外側 multi-patch の angular 領域に
食い込んで Carpet が `Abort` する（[N<28 crash 詳細](Glossary-Project-Specific#n28-grid-constraint)）。

---

## Refinement Level / maxrls

**定義**:
- **maxrls**: 最大 refinement level 数。N=9 なら rl 0〜8
- **levelsp / levelsm**: それぞれ プラス側 / マイナス側 puncture 周辺の rl 数
- 各 rl の box は親 level box の半分のサイズ

**本プロジェクトでの登場場面**:
- 公式 rpar は `maxrls=9, rlsp=rlsm=7`
- N<28 crash の本質: rl 1 のサイズ ≈ 21.27 M (xp=4.462 M を中心) と、Thornburg04 の
  内部 Cartesian patch サイズが N=28 で偶然一致するよう調整されている

---

## Thornburg04 / multi-patch

**定義**: Jonathan Thornburg が設計した **多パッチ座標系**（Cactus thorn `Llama` で実装）。
中心の **Cartesian box** の周囲を 6 つの **angular patch**（球面座標的な歪んだ立方体）で
覆う構造。波動帯 (wave zone) を効率良く解像できる。

**本プロジェクトでの登場場面**:
- GW150914 rpar が Thornburg04 を採用 (ML_BSSN 自体は Cartesian のみだが、
  patch 境界で Llama が補間)
- **Inter-patch boundary**: Cartesian box と angular patch の境界。
  Carpet の AMR と patch boundary が干渉すると `Interpolate2` thorn が
  "contains inter-patch boundaries; this is currently not supported" で abort する

---

## Apparent Horizon (見かけの地平面) / AHFinderDirect

**定義**:
- **Apparent Horizon (AH)**: 各時刻スライス上で、外向き光線の expansion がゼロになる
  最外縁の閉曲面。Event Horizon (時空全体の因果地平) より局所的に決まり、数値的に追跡しやすい
- **AHFinderDirect**: ET の AH 探索 thorn（Thornburg 2003）

**本プロジェクトでの登場場面**:
- 出力 `*.bbh` ファイルが各 BH の AH メタデータ（質量・面積・position）を保持
- マージャー時刻は「2 つの個別 AH が消えて 1 つの common AH が現れる時刻」として検出される
- qc0 smoke (Phase 3a) でも `BH_diagnostics.ah*.gp` が生成される

---

## QuasiLocalMeasures (QLM)

**定義**: AH 上で定義される **準局所量** を計算する thorn。BH の質量 (Christodoulou mass)、
スピン (Komar / dimensionless)、線運動量、角運動量などを AH 表面積分で得る。

**本プロジェクトでの登場場面**:
- 最終 BH の質量 0.95 M、スピン 0.69 を測定するのに必須
- メモリ消費要因: `num_surfaces=3` × 球面格子バッファが rank ごと複製
  → np を増やすと OOM 発生（[Phase 3b Step 1 知見](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9)）

---

## Multipole / WeylScal4 / Ψ₄ 抽出

**定義**:
- **Weyl scalar Ψ₄**: Newman-Penrose 形式で書いた曲率テンソルの "outgoing radiation" 成分。
  遠方では重力波の 2 階時間微分に比例
- **WeylScal4**: Ψ₄ をグリッド上で計算する thorn
- **Multipole**: 抽出半径の球面上で Ψ₄ を **スピン荷重 -2 の球面調和関数**
  $_{-2}Y_{\ell m}$ で展開し、$\psi^{\ell m}_4(t, r)$ 時系列を出力する thorn

**本プロジェクトでの登場場面**:
- Phase 4 (波形抽出) の入力データ源
- `Multipole` のデフォルト設定: `nradii=7, ntheta=120, nphi=240, l_max=8`
  → 1 抽出半径あたり ~120×240 の球面格子バッファを rank 複製
- N=28 で peak メモリの主因 → np 削減 or `l_max` / `nradii` 削減で対処（Phase 3c 検討課題）

---

## Inspiral / Merger / Ringdown

**定義**: 連星 BH 進化の 3 段階:

1. **Inspiral**: 重力波放射でエネルギーを失い緩やかに螺旋運動
2. **Merger**: 2 つの horizon が合体し共通 horizon を形成
3. **Ringdown**: 合体後の単一 BH が準正常モード (QNM) で振動・減衰

**本プロジェクトでの登場場面**:
- GW150914 公式値: マージャー時刻 = 899 M、初期分離 D=10 M で 6 軌道
- Phase 3c の進化長は最低でも merger まで (≥ 900 M) が望ましい
- 計算コスト都合で inspiral 短縮 (500 M まで) も検討対象（[Phase 3b Step 2 申し送り](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9)）

---

## Puncture (BH の数値表現)

**定義**: BH 内部の特異点を **解析的に既知の Brill-Lindquist 解** として切り出し、
残りの "regular part" のみを数値的に解く手法。`TwoPunctures` 初期データの基本戦略。

**本プロジェクトでの登場場面**:
- 進化中は **moving puncture gauge** (1+log slicing + Γ-driver shift) で puncture を
  追跡しながら singularity を回避
- `par_b` (分離) / `par_m_plus,minus` (質量) / spin / momentum が puncture 初期パラメータ

---

## 解像度パラメータ N

**定義**: GW150914 rpar 内で、基底格子の点数を決めるスカラー。コードでは
`n = int("@N@")`、grid spacing は概ね `dx_base ∝ 1/N`。

**本プロジェクトでの登場場面**:
- 公式 N=28、本プロジェクト目標 N=16
- N<28 では grid 構造の前提が崩れて crash（[詳細](Glossary-Project-Specific#n28-grid-constraint)）
- メモリは概ね $N^3$、計算量は $N^4$ にスケール（CFL 条件で時間ステップも N で縮む）

---

## qc0 / qc0-mclachlan

**定義**: ET tutorial 標準の "quasi-circular orbit 0" 初期データ。**等質量・無スピン**の
連星 BH を準円軌道で配置した最も軽量な BBH parfile。

**本プロジェクトでの登場場面**:
- Phase 3a (Issue #10) で **ET 本体の動作検証** に使用（GW150914 grid 問題から切り離す目的）
- 26 分で完走、ET infra の OK / NG 判定材料

---

## CFL 条件 / 時間ステップ

**定義**: 双曲型 PDE の安定性条件 $c \cdot \Delta t / \Delta x \le \text{const}$。
N を 2 倍にすると $\Delta x$ が半分になり、$\Delta t$ も半分になる
→ 同じ物理時間を解くのに iter 数 2 倍。

**本プロジェクトでの登場場面**:
- 計算量 $N^4$ スケールの根拠
- qc0 smoke の進化速度 0.002 M/iter は N 依存。N=28 GW150914 では別途実測が必要

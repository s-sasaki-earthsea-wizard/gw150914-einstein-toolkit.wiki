# Stage A 比較検証パラメータの物理的意味

Phase 4 Stage A で N=16 自前 run と Zenodo N=28 reference を比較する際、
[Issue #4](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4)
の表に並ぶ 11 個の指標がそれぞれ **何を物理的に測っているのか** を解説する。
比較戦略 (3 層, retarded time, 閾値の数値) は
[Resolution-Comparison-N16-vs-N28](Resolution-Comparison-N16-vs-N28) と
repo 内 `docs/comparison_method_n16_vs_n28.md` を参照。本ページは
**「なぜこの量を測るのか」「なぜこの閾値が物理的に妥当なのか」** に焦点を当てる。

[← Home に戻る](Home)

---

## 0. なぜこれら 11 個を測るのか

連星 BH 合体の inspiral 早期 (0 → 100 M) で **物理的に意味を持つ独立な量**
は大きく 3 種類:

| 種類 | 量 | 物理的役割 |
| --- | --- | --- |
| **時空全体の力学** | 軌道パラメータ (D, φ) | 2 BH の運動状態 |
| **個々の BH の状態** | ホライズン上の質量・スピン | inspiral 早期は近似的に保存 |
| **遠方への放射** | Ψ₄ 球面調和モード | 観測者が "見る" 重力波 |

Stage A pass 基準はこれら 3 種を全て押さえることで、N=16 が物理的に
「同じシナリオ (GW150914)」を解いていることを多角的に確認する。

---

## 1. 軌道パラメータ — 時空全体の力学を見る

### 1.1 軌道分離 D = |⃗r₁ − ⃗r₂|

**定義**: 2 BH の apparent horizon (AH) centroid 同士の 3 次元 Euclid 距離。
単位は M (太陽質量で換算した自然単位)。

**物理的意味**: ニュートン的な「2 体の距離」に相当する量。一般相対論では
座標依存性があるため厳密には gauge 量だが、**inspiral 早期では座標系
(BSSN gamma-driver) の選び方によらず安定**で、軌道進化の最も直感的な指標。

**進化のしかた**:
- Inspiral 中は重力波放射で軌道角運動量が失われ、D は単調減少
- 公式 GW150914: t=0 で D = 10 M → t=100 M で D ≈ 9.77 M (~2.3% の縮小)
  → t=899 M (merger) で D ≈ 0 (合体)
- 縮小率は近似的に Peters–Mathews 公式 ($\dot D \propto -1/D^3$) に従い、
  分離が小さいほど急速に減少する

**閾値 ±10% の物理的根拠**: 解像度差 (N=16 → 1.75 倍粗い) は主に
位相に効くため、t=100 M 時点での D の絶対値はそこまで動かない。
±10% (= ±1 M) 範囲外なら「N=16 が異なる軌道進化を辿っている」
= 検証失敗、と判断する余地ある閾値。

### 1.2 軌道角 φ = atan2(Δy, Δx)

**定義**: 2 BH の相対位置ベクトルが xy 平面上で x 軸と成す角度 [rad]。
$\varphi \in (-\pi, \pi]$。

**物理的意味**: 軌道周期 $T = 2\pi / \Omega$ (Ω は軌道角速度) のなかで
連星がどこにいるかを示す位相。Inspiral 中は $\varphi(t)$ がほぼ線形に
増加し、徐々に加速。

**Stage A での値**: t=100 M で 2.694 rad ≈ 154°。約 0.86 軌道周期相当。
公式 GW150914 は 0 → 899 M で 6 軌道なので、最初の 100 M で 1 軌道未満。

**閾値 ±0.5 rad ≈ ±28°の根拠**: 全 inspiral の累積位相が ~10 rad
程度なので、±0.5 rad は 5%。N=16 解像度差で位相がこれより遅れる
ようなら、merger 時刻も大きくずれる可能性が高い。

---

## 2. ホライズン上の量 — 各 BH の "中身" を見る

### 2.1 Apparent Horizon と "BH の質量" の難しさ

ニュートン力学では「BH の質量」は座標系によらない不変量だが、
一般相対論では **質量はテンソル** (energy-momentum) で、
時空が動的だと「全 BH の質量」を局所的に定義するのは難しい。

そこで連星 BH では、**個々の BH の質量** を AH 上の幾何学的量から
定義する **準局所質量** (quasi-local mass) を使う。本プロジェクトで
採用する 2 種類:

- **不可逆質量 (Irreducible mass)** $m_{irr}$
- **Christodoulou ホライズン質量** $M_h$ (= QLM `qlm_mass`)

それぞれ目的が違う。

### 2.2 不可逆質量 $m_{irr}$ — 熱力学的な "下限"

**定義**: AH 表面積 $A$ から
$$m_{irr} = \sqrt{\frac{A}{16\pi}}$$
で定義される量 (M 単位)。

**物理的意味**: Hawking の **面積定理** (1971) により、古典 GR では
**ホライズン総面積は時間と共に決して減らない**。すなわち
$\dot m_{irr} \geq 0$。これは熱力学第二法則の BH 版 (面積 ↔ エントロピー) で、
**inspiral 中の物理的に意味のある単調量**。

**保存性**: スピンしている Kerr BH では $m_{irr} < M_h$ で、
Penrose 過程でスピンエネルギーを引き出すと $m_{irr}$ は増えるが
$M_h$ は減る (Penrose は実現していない物理過程)。
**isolated** な BH (= 周りに物質流入なし、重力波吸収のみ) では
ほぼ一定。Inspiral 中は遠方からの重力波吸収は微小なので、**0–100 M で
$m_{irr}$ のドリフトは < 0.1%** (N=28 実測)。

**閾値 ±2% の根拠**: 物理的には ±0.1% で十分だが、AH 探索 (AHFinderDirect)
のグリッド離散化誤差が ±0.5% 程度入りうるため、解像度差の影響を
吸収するために緩めて ±2%。Stage A 早期で大幅にずれるなら **AH が
正しく追跡できていない** = 数値的崩壊の前兆。

### 2.3 Christodoulou ホライズン質量 $M_h$ — "BH の総エネルギー"

**定義**: スピンを含んだ "観測される" ホライズン質量
$$M_h^2 = m_{irr}^2 + \frac{J^2}{4 m_{irr}^2}$$
ここで $J$ は AH の角運動量 (次元あり、M² 単位)。
QLM thorn の `qlm_mass[BH1, BH2, common]` がこれを返す。

**物理的意味**: BH の **静止エネルギー** に相当。Schwarzschild BH (J=0)
では $M_h = m_{irr}$、Kerr BH (J ≠ 0) では $M_h > m_{irr}$ で、
差分 $M_h - m_{irr}$ が **回転エネルギー** に相当する (Penrose 過程で
取り出せる量)。

**保存性**: Inspiral 中は外部からのエネルギー流入 (重力波吸収) が
極めて小さいため、isolated horizon の意味でほぼ厳密に保存。
**0–100 M で $M_h$ ドリフトは < 0.05%** (N=28 実測)。

**閾値 ±0.5% の根拠**: 物理的には極めて厳しく、N=16 解像度差で
表面積分の数値誤差がやや大きくなることだけを考慮した妥当な値。
±0.5% を超えるドリフトは **物理的にあり得ない** ため失敗判定。

**初期値**:
- BH1: $M_h = 0.5539$ M (公式 36/65 = 0.5538 と整合; 1/(1+q) で q=29/36)
- BH2: $M_h = 0.4462$ M (公式 29/65 = 0.4462 と整合)
- 合計: 1.0001 M ≈ 1 M (= 全質量を 1 と規格化した自然単位の確認)

### 2.4 角運動量 $J$ と無次元スピン $\chi$

**定義**:
- $J$: AH 上で Killing 1-form を使って計算される角運動量 (次元あり、M² 単位)。
  QLM `qlm_spin` が返す
- $\chi = J / M_h^2$: 無次元スピン (Kerr 慣習)。$|\chi| \leq 1$ が
  古典 GR で許される範囲 (= 宇宙検閲仮説)

**物理的意味**: Kerr BH の "回転の度合い"。
- $\chi = 0$: Schwarzschild (回転なし)
- $|\chi| = 1$: 極限 Kerr (event horizon と inner horizon が一致)
- 符号: BH スピン軸が軌道角運動量と同方向なら $+$、逆方向なら $-$

GW150914 の rpar 設定:
- $\chi_1 = +0.31$: BH1 のスピンは軌道方向に揃う (順行)
- $\chi_2 = -0.46$: BH2 のスピンは軌道に逆行

→ "anti-aligned" 構成。これが GW150914 観測の特徴の一つ。

**保存性**: $M_h$ と同じく isolated horizon でほぼ厳密に保存。
**0–100 M でドリフトは < 3 × 10⁻⁴** (N=28 実測、検算で初期値 0.31 / -0.46
と完全一致を確認済み)。

**閾値 ±0.005 (絶対値) の根拠**: スピンは Kerr の重要パラメータで、
ringdown 期の QNM 周波数に直接影響する。0.005 = 1.6% (BH1) ~ 1% (BH2)
で、**N=16 解像度差で許容できる最大ノイズ** を見積もった値。
これを超えると Stage B/C での ringdown 検証が破綻する可能性大。

### 2.5 Areal radius $R_{areal} = \sqrt{A/(4\pi)} = 2 m_{irr}$

**定義**: AH 表面積から $R = \sqrt{A/(4\pi)}$ として定義する球の半径
(= 同じ表面積を持つ Euclid 球)。Schwarzschild BH では event horizon 半径
$2M$ と等しく、Kerr では $2 m_{irr}$。

**物理的意味**: BH の "大きさ" の幾何学的指標。$m_{irr}$ と一対一対応するので、
独立な情報量は持たない (ので Stage A pass 判定には含めない) が、
プロット上で「BH のサイズ感」を可視化するのに使う。

**初期値**: BH1 = 1.094 M, BH2 = 0.867 M。BH1 の方が ~26% 大きい。

---

## 3. 重力波 — 遠方の観測者が見る信号

連星 BH 合体の **科学的アウトプット** は重力波そのものなので、Stage A
ではこれを最も注意深く評価する。

### 3.1 Weyl scalar $\Psi_4$ — Newman-Penrose 形式

**定義**: Newman-Penrose null tetrad $(l, n, m, \bar m)$ に対し、
Weyl 曲率テンソル $C_{abcd}$ から
$$\Psi_4 = -C_{abcd} n^a \bar m^b n^c \bar m^d$$
で定義される複素数のスカラー量。**outgoing 重力放射** 成分を符号化する。

**物理的意味**: 遠方 ($r \to \infty$) では
$$\Psi_4 \to \ddot{h}_+ - i\, \ddot{h}_\times$$
と GW strain $h_{+,\times}$ の **2 階時間微分** に比例する。
LIGO が直接測るのは $h$、シミュレーションが測るのは $\Psi_4$、
両者は 2 回時間積分で繋がる。

**なぜ $h$ でなく $\Psi_4$ を出力するか**:
- $\Psi_4$ は曲率テンソルから直接定義 → gauge 不変性が良い
- 数値的には $\Psi_4 \to 0$ at $r \to \infty$ が早く (∝ $1/r$)、
  有限抽出半径での "波" として読み取りやすい
- 積分定数の選び方が 1 回必要 ($h$ にすると 2 回)

### 3.2 スピン荷重球面調和分解 — $(\ell, m)$ モード

**展開**: 抽出半径 $r$ の球面上で
$$\Psi_4(t, r, \theta, \phi) = \sum_{\ell=2}^{\infty} \sum_{m=-\ell}^{\ell}
  \psi_4^{\ell m}(t, r) \, _{-2}Y_{\ell m}(\theta, \phi)$$
ここで $_{-2}Y_{\ell m}$ は **スピン荷重 -2 の球面調和関数**。

**物理的意味**: 各 $(\ell, m)$ モードは異なる "形" の重力波放射を表す。
$\ell$ は角度方向の細かさ (大きいほど高次極)、$m$ は軌道面 (xy 平面)
回転に対する位相の巻き方。

**Multipole thorn**: ET の `Multipole` thorn が $\psi_4^{\ell m}(t)$
時系列を出力。Zenodo データは $\ell$ = 0〜8 の全 81 モード × 7 抽出半径 ([100, 115, 136, 167, 214, 300, 500] M) を含む。

### 3.3 なぜ (2, 2) モードが主要か

連星 BH (= 軌道面に対称な 2 体運動) の重力波放射は、
**四重極公式** (quadrupole formula, 1916 Einstein) により
$$\Psi_4 \sim \dddot{Q}_{ij}$$
と質量四重極モーメント $Q_{ij}$ の 3 階時間微分に比例する。
この $Q_{ij}$ を球面調和に分解すると、軌道面内回転 ($\propto e^{-2i\Omega t}$)
の主要寄与は **$\ell = 2$, $m = \pm 2$** に集中する。

具体的振幅比 (公式 GW150914 inspiral):
- $\psi_4^{22}$: 主要モード (~100%)
- $\psi_4^{20}$: ~5% (軌道面に直交方向)
- $\psi_4^{33}, \psi_4^{44}$: 数 %〜10%、merger に近づくほど寄与増

→ Stage A 比較は **(2, 2) モードに絞る**。Stage C で merger 後の
ringdown を見る場合は higher mode も重要になる。

### 3.4 振幅 $|\psi_4^{22}|$ と位相 $\arg(\psi_4^{22})$ を別々に見る理由

複素数 $\psi_4^{22}(t, r) = A(t) e^{i\phi(t)}$ に対し、
振幅 $A$ と位相 $\phi$ は **物理的に異なる情報** を持つ:

- **位相 $\phi(t)$**: 軌道周波数 $\Omega(t) \approx \dot\phi/2$ に対応 (m=2 因子)。
  軌道進化の "速さ" を反映。inspiral 中は徐々に加速 (chirp)
- **振幅 $A(t)$**: 軌道分離 D と質量比 q から定まる。$A \propto (M\Omega)^{2/3}/r$
  の post-Newtonian 関係に従う

**解像度差の影響の違い**:
- **位相**: 解像度差で軌道進化が早くなる/遅くなる → 累積誤差が線形に貯まる
  → N=16 では数 rad の偏差が出うる
- **振幅**: $\Psi_4$ は曲率の 4 階微分量 → 数値微分の誤差が大きく出る
  → N=16 で 30–50% の振幅低下が予想される

→ 閾値も別々:
- 位相: ±0.5 rad (= ±28°)
- 振幅: **±50% 暫定** (provisional, overall_pass 不参入)

### 3.5 抽出半径と retarded time

$\Psi_4$ は半径 $r$ の球面で抽出する。実際に LIGO が観測するのは
$r \to \infty$ の極限なので、有限 $r$ の値は近似値。

**因果性の問題**: t=0 の initial data から放射された波が半径 $r$ に
届くのに $t \gtrsim r$ かかる (M=1, c=1 自然単位)。Stage A の t=100 M は
**r=100 ぎりぎり到達、r > 100 では未到達**。

→ Stage A 比較は **r=100 M の主判定** にし、r=115, 136, ... の値は
"波が来ていない領域" として参考表示。Stage B/C で複数半径の振幅比較を
する場合は **retarded time** $t_{ret} = t - r$ で揃える必要がある。

詳細は [Resolution-Comparison-N16-vs-N28](Resolution-Comparison-N16-vs-N28#4-ψ4-retarded-time-の罠) 参照。

---

## 4. self-consistency 検証量 (Zenodo に対応データなし)

これらは **N=16 自前 run 単体** で評価する量。Zenodo データに含まれない
ため絶対値の比較はできず、「単一 run 内で時間方向に発散しないか」を確認する。

### 4.1 Hamiltonian / Momentum constraint norm

**定義**: ADM/BSSN 形式の **拘束方程式**:
- Hamiltonian constraint: $\mathcal{H} = R - K_{ij} K^{ij} + K^2 = 0$ (時刻ごと、空間全体)
- Momentum constraint: $\mathcal{M}_i = \nabla_j (K^{ij} - g^{ij} K) = 0$

initial data は完全に拘束を満たすが、時間進化の数値誤差で **拘束違反**
が発生し、$\|\mathcal{H}\|_{L^2}$, $\|\mathcal{M}_i\|_{L^2}$ が時間と共に増える。

**物理的意味**: 拘束違反が大きい = **数値解が Einstein 方程式の解
から外れている**。発散していれば解像度不足で run 全体が信頼できない。

**Stage A での扱い**: B2/D3 (= N=16 rpar への constraint 出力有効化) 完了後に
追加判定。現状の本リポジトリは constraint 出力なしで run 投入する設計。

### 4.2 $m_{irr}$ / $\chi$ の時間ドリフト

**定義**: 0 ≤ t ≤ 100 M 区間内での max - min。

**物理的意味**: 上記 §2.2, §2.4 で「物理的にほぼ保存される量」と
書いた性質を、N=16 自前 run 内で実際に確認する。Zenodo データは
N=28 で検証済みだが、N=16 でも同じ保存性が成り立つはず。

**閾値**:
- $m_{irr}$ ドリフト < 1% (N=28 実測 0.05% に対し 1 桁緩い)
- $\chi$ ドリフト < 0.01 (N=28 実測 3 × 10⁻⁴ に対し 30 倍緩い)

→ 解像度差を吸収しつつ、物理が壊れていればすぐ気付く閾値。

---

## 5. 閾値の物理的妥当性まとめ表

| 量 | 物理的保存性 | N=28 実測ドリフト | Stage A 閾値 | 余裕度 |
| --- | --- | --- | --- | --- |
| $D$ | 単調減少 (~2.3% in 100 M) | 該当値 9.773 ± noise | ±10% | ~4× margin |
| $\varphi$ | 単調増加 (chirp) | 2.694 ± noise | ±0.5 rad | ~10° margin |
| $m_{irr}$ | 単調増加 (面積定理) | < 0.1% | ±2% | ~20× |
| $M_h$ | 厳密保存 (isolated) | < 0.05% | ±0.5% | ~10× |
| $\chi$ | 厳密保存 (isolated) | < 3×10⁻⁴ | ±0.005 | ~17× |
| $\arg \psi_4^{22}$ | inspiral 線形成長 | 該当値 -0.674 | ±0.5 rad | ~5° margin |
| $|\psi_4^{22}|$ | 後ほど決定 | 該当値 1.67×10⁻⁵ | ±50% **暫定** | overall_pass 不参入 |

質量・スピン系は N=16 で多少ドリフトしても余裕でパスする閾値。
逆に **D / φ / 振幅** は解像度差が一番出やすい量で、これらが threshold を
ぎりぎり外れる可能性は十分ある (= 検証として意味のある閾値)。

---

## 関連リンク

- 比較戦略 (3 層 + retarded time): [Resolution-Comparison-N16-vs-N28](Resolution-Comparison-N16-vs-N28)
- Stage A pass 基準の数値表: [Issue #4](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4)
- 閾値の数値仕様 + JSON スキーマ: repo 内 `docs/comparison_method_n16_vs_n28.md`
- 各概念の標準定義:
  - [Apparent Horizon / AHFinderDirect](Glossary-Numerical-Relativity#apparent-horizon-見かけの地平面--ahfinderdirect)
  - [QuasiLocalMeasures (QLM)](Glossary-Numerical-Relativity#quasilocalmeasures-qlm)
  - [Multipole / WeylScal4 / Ψ₄ 抽出](Glossary-Numerical-Relativity#multipole--weylscal4--ψ₄-抽出)
  - [Inspiral / Merger / Ringdown](Glossary-Numerical-Relativity#inspiral--merger--ringdown)

## 参考文献 (一般教科書レベル)

- Hawking & Ellis "The Large Scale Structure of Space-Time" (1973) — Chap 9 BH 熱力学
- Chandrasekhar "The Mathematical Theory of Black Holes" (1983) — Newman-Penrose
- Baumgarte & Shapiro "Numerical Relativity" (2010) — 全般、ADM/BSSN/horizon
- Maggiore "Gravitational Waves Vol.1, 2" (2007/2018) — quadrupole, ψ4, post-Newtonian
- Boyle+ "High-accuracy comparison of numerical relativity simulations with post-Newtonian expansions" PRD 76, 124038 (2007) — 解像度収束の実例

# LIGO 観測データとの比較 (Phase 6)

本ページは、本プロジェクトの GW150914 シミュレーションを、LIGO が 2015 年 9 月 14 日に観測したデータと比べた結果を、非専門家にもたどれるようにまとめる。
比べたシミュレーションは、N=16 の通し run (0 → 1700 M を 1 回の起動で計算) と、公式の N=28 (Zenodo [10.5281/zenodo.155394](https://doi.org/10.5281/zenodo.155394)) の 2 つ。
再現の手順は README の [Phase 6 節](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/README.md#phase-6-comparison-with-ligo-observations) ([日本語版](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/readme/README.ja.md#phase-6-ligo-観測データとの比較))、作業の記録は [Issue #27](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/27)、[PR #31](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/pull/31)、[PR #35](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/pull/35) にある。

> 数値と図は commit [`996eef2`](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/tree/996eef2698657e56fc4cf2690828f2701aa09a6b/docs/figures/phase6) ([PR #38](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/pull/38)) の `docs/figures/phase6/` から取った。
> 図は `3d20d8b3e898` で生成したもので、各図の下端にも書いてある。
> 以前の図 (`a714be1ab067` で生成) から数値は変わっていない。
> 変えたのは NR strain の図で、N=28 を破線にし、M_det を小数 2 桁で書いた。

---

## 1. 何を比べたか

| 区分 | 比べたもの | 相手 |
| --- | --- | --- |
| A. パラメータ | q、χ_eff、M_f/M、χ_f | GWTC-1 の中央値と 90% 信用区間 (GWOSC event API v3) |
| B. 波形 | (2, ±2) モードの strain | 白色化した H1 / L1 の strain、PRL 116, 061102 の Fig. 1 の公開データ (35–350 Hz) |

- 白色化は、strain を雑音のパワースペクトル密度 (PSD) の平方根で割って、周波数ごとの雑音の大きさをそろえる処理。PSD はデータ自身から Welch 法で見積もった。
- やっていないこと: マッチドフィルタの match / SNR と、フルのパラメータ推定 (2026-12-12 に範囲外と決めた)。
- 使ったのはホストの numpy / scipy / h5py / matplotlib だけで、LIGO の解析ライブラリ (gwpy、pycbc) は使っていない。

## 2. シミュレーションの数値を観測の単位に直す

数値相対論は G = c = 1、質量の単位 M = 1 で計算するので、観測と比べるには物理単位に直す。

| 量 | 値 | 由来 |
| --- | --- | --- |
| 質量の単位 M | m1 + m2 | TwoPunctures の `target_M_plus + target_M_minus = 1` (ADM 質量ではない) |
| 検出器系の全質量 M_det = (1 + z)(m1 + m2) | 72.16 M☉ | GWTC-1 の中央値 |
| 光度距離 d_L | 440 Mpc | GWTC-1 の中央値 |
| 時間の換算 | 1 M ≈ 0.355 ms | G M_det / c³ |

- M を m1 + m2 にとっているので、シミュレーションの M_f/M は LIGO の M_f / (m1 + m2) とそのまま比べられる。
- 重力波は ψ4 (Weyl スカラー、遠方では h の時間 2 階微分) として、半径 r = 500 M の球面で抽出している。無限遠への外挿はしていない。
- ψ4 から h へは、周波数領域で 2 回積分する FFI (fixed-frequency integration) で戻す。2 回の積分は −ω² で割ることに当たり、低周波で発散しないよう、|ω| が ω0 より小さい成分は ω0² で割る。ω0 はジャンク放射の後の (2,2) モードの角周波数の 0.75 倍。
- 初期データに由来するジャンク放射は、遅延時間 t_ret < 150 M を切り捨て、150–200 M は Planck 窓でなめらかに立ち上げる。

## 3. 振幅は「予言」ではなく「フィット」

- (2, ±2) モードだけなら、検出器が感じる strain は a cos Φ(t) + b sin Φ(t) の形に書ける。
- 連星の傾き角、偏極角、検出器のアンテナ応答は、すべてこの (a, b) に吸収される。そのため傾き角などの値は要らない。
- 検出器ごとに、時刻のずれ τ を格子探索しながら (a, b) を最小二乗で求めた。自由パラメータは時刻・振幅・位相の 3 つ。
- 振幅はデータに合わせているので、振幅が合うこと自体は検証にならない。見ているのは、位相の進み方 (chirp) と波形の形が合うかどうか。
- 当てはまりは、フィット窓の中の R² = 1 − |y − model|² / |y|² で測る (平均を引かない形)。
- フィット窓は、白色化 strain で GPS 1126259462.4 から −0.20〜+0.05 s、PRL Fig. 1 で 0.25〜0.46 s。

## 4. 結果: パラメータ

| 量 | LIGO (GWTC-1) | N=16 | N=28 (Zenodo) |
| --- | ---: | ---: | ---: |
| q = m1/m2 | 1.163 (中央値どうしの比) | 1.241 | 1.241 |
| χ_eff | −0.01 (+0.12/−0.13) | −0.034 ✓ | −0.034 ✓ |
| M_f/M | 0.953 (中央値どうしの比) | 0.9518 | 0.9527 |
| χ_f | 0.69 (+0.05/−0.04) | 0.693 ✓ | 0.688 ✓ |

✓ は LIGO の 90% 信用区間に入ることを表す。
q と M_f/M は成分の事後分布に相関があり、区間を単純に伝播できないので、中央値どうしの比だけを出している。

- q と χ_eff は rpar の初期条件 (q = 36/29、χ1 = 0.31、χ2 = −0.46) から計算した値で、シミュレーションの結果ではない。2 つの解像度で同じなのはそのため。
- M_f と χ_f は、merger (共通ホライズンの初検出) の 50 M 後に、共通ホライズンから測った値。
- q = 1.24 が LIGO の中央値の比 1.16 より大きいのは、公式の rpar がこの値を選んでいるため。

![GW150914 のパラメータ。q、χ_eff、M_f/M、χ_f について、LIGO GWTC-1 の中央値 (χ_eff と χ_f は 90% 信用区間つき) と、N=28、N=16 の値を並べた図](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/996eef2698657e56fc4cf2690828f2701aa09a6b/docs/figures/phase6/parameters.png)

## 5. 結果: 波形

| | N=16 H1 | N=16 L1 | N=28 H1 | N=28 L1 |
| --- | ---: | ---: | ---: | ---: |
| 白色化 strain へのフィット R² | 0.58 | 0.46 | 0.58 | 0.46 |
| PRL Fig. 1 の観測データへのフィット R² | 0.75 | 0.72 | 0.75 | 0.72 |
| PRL Fig. 1 の LIGO NR 波形へのフィット R² | 0.90 | 0.90 | 0.90 | 0.90 |
| 振幅倍率 (白色化 strain へのフィット) | 0.54 | 0.44 | 0.54 | 0.44 |

- 参考: PRL Fig. 1 の LIGO NR 波形を観測データにフィットせずに重ねると、R² は 0.76 (H1) / 0.69 (L1)。こちらのフィットもこれと同じ程度の当てはまりになっている。
- 振幅倍率は、d_L = 440 Mpc で軌道面を真上から見た (face-off) ときの振幅に対する、フィットした振幅の比。傾き角とアンテナ応答の分だけ 1 より小さくなるが、(a, b) にまとめて吸収しているので内訳は出せない。

![35–350 Hz の帯域通過 strain。H1 と L1 それぞれで、PRL Fig. 1 の観測データ、LIGO NR 波形、データにフィットした N=16 と N=28 の波形を重ねた図](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/996eef2698657e56fc4cf2690828f2701aa09a6b/docs/figures/phase6/prl_fig1_style.png)

![白色化した H1 と L1 の strain (20–500 Hz) に、時刻・振幅・位相をフィットした N=16 と N=28 の波形を重ねた図](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/996eef2698657e56fc4cf2690828f2701aa09a6b/docs/figures/phase6/whitened_strain.png)

### H1 と L1 の到着時刻の差

- 検出器ごとに独立にフィットした時刻の差は、H1 − L1 = +7.00 ms (N=16)、+7.10 ms (N=28)。H1 のほうが後に届いている。
- 位相差は −2.88 rad (N=16)、−2.95 rad (N=28) で、ほぼ π (符号の反転) になっている。
- PRL 116, 061102 の Fig. 1 のキャプションは、信号が L1 に先に届き、H1 には 6.9 (+0.5/−0.4) ms 遅れて届いたと書いている。比較のため、H1 のデータをその分ずらし、両検出器の向きの違いを考えて反転して重ねている。
- こちらの 2 つの値はこの区間に入り、符号の反転とも合う。2 地点間を光が伝わる時間 (約 10 ms) の内側でもある。

### N=16 と N=28 で R² が同じになる理由

- 観測データへの R² は、N=16 と N=28 で小数 2 桁まで同じ。
- 各テンプレートは、strain 振幅 |h| のピークを時刻ゼロにそろえてからフィットする。
- ピークの遅延時間 (r = 500 M での t − r_*) は N=16 で 920.048 M、N=28 で 895.405 M で、差は 24.6 M ≈ 8.8 ms。この差はフィットの前に消える。
- 共通ホライズンの初検出 (merger 時刻) も N=16 のほうが 26.4 M (+2.94%) 遅いが、この時刻はフィットに使わない。
- フィットした時刻ずれの差は 0.5 ms (PRL Fig. 1、H1)。
- 観測データがこの 2 つの波形を区別できるかは調べていない。

![N=16 (実線) と N=28 (破線) の NR strain h+ を、|h| のピークを時刻ゼロにそろえて並べた図 (モード (2, ±2)、r = 500 M、M_det = 72.16 M☉、d_L = 440 Mpc、face-off)](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/996eef2698657e56fc4cf2690828f2701aa09a6b/docs/figures/phase6/nr_strain.png)

ピークにそろえると、インスパイラルの途中では N=16 の山が N=28 より少し早い時刻に来る。
N=16 のほうが、ピークに達するまでに 24.6 M 長くかかったことに当たる。

## 6. 確かめていないこと

- 観測データが N=16 と N=28 の波形を区別できるか。
- PRL Fig. 1 風の図で、0.25–0.33 s の自前 NR の振幅が LIGO NR より大きい理由。こちらは Butterworth の帯域通過フィルタ (filtfilt) だけを使い、PRL Fig. 1 は帯域除去フィルタも使っている。この違いによるとみているが、確かめていない。
- PRL Fig. 1 の公開データの時刻原点。キャプションは時刻を 2015-09-14 09:50:45 UTC (= GPS 1126259462) 起点としていて、こちらの仮定と同じ。ただしデータファイル側の説明では確かめていない。フィットでは時刻を自由パラメータにしている。
- PRL Fig. 1 の LIGO NR 波形が、どの数値相対論シミュレーションのものか。

## 7. データの出典

- 各図の下端に、使ったデータの出典 (GWOSC、Zenodo N=28) と生成元の版を入れている。
- 出典の一覧と、GWOSC が求める謝辞の全文は、README の [Data credits](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/README.md#data-credits) にある。
- PRL Fig. 1 のキャプションと本文: B. P. Abbott et al. (LIGO Scientific Collaboration and Virgo Collaboration), "Observation of Gravitational Waves from a Binary Black Hole Merger", Phys. Rev. Lett. 116, 061102 (2016), <https://doi.org/10.1103/PhysRevLett.116.061102> (CC BY 3.0)。2026-12-16 に原文で確認した。

## 8. 関連ページ

- [解像度差を吸収する N=16 vs N=28 比較手法](Resolution-Comparison-N16-vs-N28)
- [Stage A 比較検証パラメータの物理的意味](Validation-Parameters-Physics) (ψ4 と h の関係、抽出半径)
- CLAUDE.md の [Phase 6 メモ](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/3598aa88270e44675359be7b16d5e012f920f98f/CLAUDE.md#phase-6-メモ-ligo-観測データとの比較-issue-27) (作業メモ、日本語)
- 用語集: [Numerical Relativity](Glossary-Numerical-Relativity)、[プロジェクト固有](Glossary-Project-Specific)

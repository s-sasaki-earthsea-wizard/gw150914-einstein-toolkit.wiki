# 用語集: Einstein Toolkit インフラ

[← Home に戻る](Home)

本ページでは、Einstein Toolkit (ET) 固有のソフトウェア・コンポーネントと
それらの用語をまとめる。

---

## Cactus / Flesh / Thorn

**定義**:
- **Cactus**: 物理シミュレーション用の汎用フレームワーク（Goodale et al. 2003）
- **Flesh**: Cactus 本体（スケジューラ、parameter parser、I/O ドライバ）
- **Thorn**: モジュール単位。物理ソルバ・I/O・解析 etc が thorn として実装される

**本プロジェクトでの登場場面**:
- ET = Cactus + thorn の集合（800+ thorn）
- ビルド成果物 `cactus_sim` (832 MB) が flesh + 全 thorn のリンク済みバイナリ
- 主要 thorn: `TwoPunctures`, `ML_BSSN`, `Carpet`, `AHFinderDirect`,
  `QuasiLocalMeasures`, `WeylScal4`, `Multipole`

---

## ActiveThorns

**定義**: parameter file 冒頭で `ActiveThorns = "..."` と宣言する **有効化リスト**。
リンクされていても宣言されない thorn は実行時に休眠する。

**本プロジェクトでの登場場面**:
- Level 1 テスト `test_generated_par_contains_required_thorns` が
  必須 thorn の宣言を検査
- GW150914 rpar はおよそ 60 thorn を ActiveThorns に列挙

---

## SimFactory (`sim` コマンド)

**定義**: ET 公式のジョブ投入・管理ユーティリティ。machine 定義 (ini) と
simulation の概念を提供し、ローカル / クラスタを統一インターフェースで扱う。

**本プロジェクトでの登場場面**:
- ビルド: `sim setup-silent` → `sim build` (Dockerfile 内)
- machine ini を手作りせず、`setup-silent` の自動検出に任せている
  ([Phase 1 セッションノート](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/1) 参照)
- 本プロジェクトでは run は SimFactory ではなく `mpirun` 直叩きで起動

---

## Kruskal release / GetComponents / thornlist

**定義**:
- **Kruskal release**: ET の 2025-05-29 リリース、タグ `ET_2025_05`
- **GetComponents (CRL)**: thornlist に従って各 thorn を Bitbucket / GitHub から
  チェックアウトする Perl スクリプト
- **thornlist**: リリースに含まれる全 thorn の一覧 (URL + branch)

**本プロジェクトでの登場場面**:
- Dockerfile の "GetComponents" ステップで Kruskal の thornlist を取得
- リリース選定の経緯: 当初 `ET_2025_11` を仮置きしていたが、実在は `ET_2025_05`
  ([Phase 1 セッションノート](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/CLAUDE.md#環境構築メモ-phase-1))

---

## Formaline

**定義**: ビルド時のソースコード一式を実行バイナリ内に **git コミットとして埋め込む** thorn。
再現性のため、シミュレーション出力ディレクトリに `formaline-jar-*.txt` として展開される。

**本プロジェクトでの登場場面**:
- **罠**: Docker の `USER` ディレクティブは UID のみ切替で `$USER`/`$HOME` を
  設定しないため、Formaline の内部 git commit が空 identity で死ぬ
- **対処** (Dockerfile):
  ```dockerfile
  ENV USER=etuser HOME=/home/etuser
  RUN git config --global user.name "Einstein Toolkit Builder" && \
      git config --global user.email "etuser@gw150914-et.local"
  ```

---

## rpar vs par

**定義**:
- **par**: Cactus の parameter file（`Cactus::cctk_itlast = 100` のような key=value 列）
- **rpar**: Einstein Toolkit ギャラリーで使われる **par を生成する Python スクリプト**。
  解像度 (N)、wall time、simulation 名などを引数化し、計算後の派生値（Δt や grid サイズ）も
  Python ロジックで決定する

**本プロジェクトでの登場場面**:
- GW150914.rpar は以下の生成パイプライン:
  1. プレースホルダ `@N@`, `@SIMULATION_NAME@`, `@WALLTIME_HOURS@` を文字列置換
  2. `python3 <rpar>` 実行 → 同名 `.par` を同ディレクトリに出力
  3. (option) 生成後 `.par` に `apply_overrides` でパラメータ追記
- Level 1 テスト `tests/test_parfile_generator.py` が ① ② を検証
- rpar 原本は git 管理外、`make fetch-parfile` で取得 + sha256 sidecar 照合

---

## Carpet (AMR driver)

**定義**: ET の **AMR ドライバ** thorn 群（`Carpet`, `CarpetLib`, `CarpetIOHDF5`,
`CarpetRegrid2`, ...）。BSSN や TwoPunctures は Carpet を介して grid メモリにアクセスする。

**本プロジェクトでの登場場面**:
- Refinement 構造の管理は `CarpetRegrid2`
- HDF5 出力は `CarpetIOHDF5`
- Carpet の **buffer zones** が N<28 crash の物理的原因
  → [Numerical Relativity 用語集の Carpet 節](Glossary-Numerical-Relativity#adaptive-mesh-refinement-amr--carpet)

---

## CarpetIOHDF5 / Checkpoint / IO::recover

**定義**:
- **CarpetIOHDF5**: AMR データを HDF5 として書き出す I/O thorn
- **Checkpoint**: 現在の grid function 全てを HDF5 に保存し、後で再開できる仕組み
- **IO::recover**: `"no"` (新規)、`"auto"` (自動検出)、`"manual"` (明示指定) を取る
  パラメータ。recover=auto で古い checkpoint を誤って拾うトラブルあり

**本プロジェクトでの登場場面**:
- Phase 3a smoke では checkpoint **完全無効化** (5 パラメータ overrides) で動作
- HDF5 1.10.4 + 複数 MPI rank の checkpoint POSIX lock 問題の影響を回避
  → [HDF5 file locking](Glossary-Computer-Architecture#hdf5-file-locking)
- Phase 3c 本番では checkpoint 必須 → `parallel HDF5` または `per-proc` モード検討課題

---

## CCTK / cctk_itlast / cctk_initial_time

**定義**: Cactus の名前空間プレフィックス。`Cactus::cctk_itlast = 100` で
"100 イテレーションで停止" の意。`Cactus::terminate = "iteration"` と組み合わせて使う。

**本プロジェクトでの登場場面**:
- Level 2 テストで `cctk_itlast = 0` + `terminate = iteration` により
  TwoPunctures (initial) のみ実行して即終了
- Phase 3b Step 2 では `cctk_itlast = 16` (16 iter だけ進化)

---

## TimerReport

**定義**: Cactus の組み込みプロファイラ thorn。実行終了時に各 schedule bin の
経過時間 (% と秒) を ASCII テーブルで stderr に出す。

**本プロジェクトでの登場場面**:
- qc0 smoke の TimerReport 実測:
  - CCTK total: 1575 秒
  - TwoPunctures: 85.8% (1352 秒)
  - Evolve: 6.4% (100 秒)
- 性能 bottleneck の特定に使用

---

## Kuibit

**定義**: Python ライブラリ (PyPI: `kuibit`)。ET 出力 (HDF5 / ASCII) を
**Pythonic に解析・可視化**する。Multipole 出力からの波形再構成、horizon 軌跡、
gauge 不変量計算などを提供。

**本プロジェクトでの登場場面**:
- `requirements.txt` で `kuibit==1.5.0` をピン
- Phase 4 (波形プロット)・Phase 5 (3D 可視化) で使用予定
- Dockerfile から `ARG KUIBIT_RELEASE` を撤廃し requirements.txt に集約済

---

## Llama / multi-patch infrastructure

**定義**: ET の **multi-patch** インフラ thorn。Cartesian 中心 + 6 angular patch の
[Thornburg04](Glossary-Numerical-Relativity#thornburg04--multi-patch) 配置を実装。

**本プロジェクトでの登場場面**:
- GW150914 rpar が Llama を介して Thornburg04 patch を構築
- Carpet AMR と Llama patch が干渉する境界が `Interpolate2` の crash 起因点

---

## Kranc

**定義**: 物理方程式の **Mathematica 表式から Cactus thorn のソースコードを自動生成**する
パッケージ。McLachlan の `ML_BSSN` thorn は Kranc で生成されている。

**本プロジェクトでの登場場面**:
- 直接編集する場面は無いが、`ML_BSSN.cc` が機械生成コードであることを理解しておくと
  デバッグ時の見通しが良い

---

## CarpetRegrid2

**定義**: Carpet の AMR 領域を **動的に再配置** する thorn。puncture が動くと
それを追従して refinement box を平行移動・更新する。

**本プロジェクトでの登場場面**:
- BBH では 2 つの puncture を `position_x_1, _2` などのパラメータで追従
- regrid 頻度（`regrid_every`）はメモリと精度のトレードオフ

---

## Multipole / nradii / l_max（再掲、ET 設定として）

**Multipole 設定の意味** (parfile 内):

```
Multipole::nradii  = 7        # 抽出半径の数
Multipole::ntheta  = 120      # 球面 θ 方向格子点
Multipole::nphi    = 240      # 球面 φ 方向格子点
Multipole::l_max   = 8        # 球面調和の最大 ℓ
```

**メモリインパクト**:
- 1 抽出半径あたり ~120×240 ≈ 28,800 点の球面バッファ
- これが nradii × num_variables 倍され、各 MPI rank で複製される
- N=28 GW150914 で peak メモリの主因
  ([Phase 3b Step 1 知見](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9))

**Phase 3c 本番に向けた削減候補**:
- `nradii=7→3` (90 / 100 / 200 M のみ抽出)
- `l_max=8→4` (高次 mode を諦める、GW150914 主成分は ℓ=2,m=±2)

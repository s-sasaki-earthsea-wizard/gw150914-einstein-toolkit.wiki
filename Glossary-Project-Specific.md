# 用語集: 本プロジェクト固有

[← Home に戻る](Home)

本ページでは、[gw150914-einstein-toolkit](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit)
リポジトリに固有の **設計判断・経緯・固有用語** をまとめる。

---

## GW150914

**定義**: 2015 年 9 月 14 日に LIGO Hanford / Livingston が **初めて直接検出**した
重力波イベント。約 1.3 億光年先の連星 BH 合体由来。

| 物理パラメータ | 値 |
| --- | --- |
| 初期分離 D | 10 M |
| 質量比 q = m₁/m₂ | 36/29 ≈ 1.24 |
| スピン χ₁ = a₁/m₁ | 0.31 |
| スピン χ₂ = a₂/m₂ | -0.46 |

**期待される出力**（公式ギャラリー値）:

| 項目 | 値 |
| --- | --- |
| 軌道数 | 6 |
| マージャーまでの時間 | 899 M |
| 最終 BH 質量 | 0.95 M |
| 最終 BH スピン (無次元) | 0.69 |

参考: [`docs/Binary Black Hole.pdf`](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/blob/main/docs/Binary%20Black%20Hole.pdf)
（原典: <https://einsteintoolkit.org/gallery/bbh/index.html>）

---

## Phase 計画 (3a / 3b / 3c 分割)

公式 GW150914.rpar は N=28 前提の grid 設計で N<28 では crash する
([N=28 grid 制約](#n28-grid-constraint))。**grid 改変と本番実行を同時に debug すると
切り分けが困難** なため、Phase 3 を 3 段階に分割した。

| Phase | 内容 | Issue | 状態 |
| --- | --- | --- | --- |
| 3a | qc0-mclachlan で ET infra feasibility | [#10](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/10) | ✅ smoke 26 分完走 |
| 3b | GW150914 N=28 / N=16 feasibility 実測 | [#9](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9) | 🚧 進行中 |
| 3c | GW150914 本番実行 | [#3](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/3) | 未着手 |

**設計意図**: 3a を通過すれば 3b の debug は純粋に grid に集中できる。
3a で ET 本体は OK と保証されるため、3b の crash は grid 由来と即断できる。

---

## N=28 grid 制約

**症状**: GW150914.rpar で N<28 を指定すると以下で crash:

```
WARNING in Interpolate2/test.cc:77:
  -> Refinement level 1 contains inter-patch boundaries; this is currently not supported
cactus_sim: Carpet/helpers.cc:275: Carpet::Abort: Assertion `0' failed.
```

**原因**: 公式 rpar の grid structure は **N=28 前提で設計**されている。

- `maxrls = 9` 固定、refinement level 数 `rlsp = rlsm = 7` は N に非依存
- Refinement level 1 の box サイズ (≈21.27 M) は N=28 での Thornburg04
  内部 Cartesian パッチ内に**完全に収まる**よう調整されている
- **N<28 では Carpet buffer zone が物理単位で拡大** → level 1 box が
  angular patch に食い込む → Interpolate2 が inter-patch 境界を検出して
  Cactus::Abort

**対応候補** (Issue #9 で検討):
- 候補 A: `maxrls` を 8 以下に下げる（level 1 の box サイズが縮小）
- 候補 B: `sphere_inner_radius` の N 依存丸めを調整
- 候補 C: `levelsp`/`levelsm` の最外層サイズに上限を設ける

原本 rpar は改変せず、`apply_overrides` 機構か `@MAXRLS@` 追加プレースホルダで対応する方針。

**Phase 3b の方針転換**: 当初 N=16 grid 改変が本筋だったが、ユーザ判断で
**まず N=28 が本環境に載るか実測** → 載らなければ N=16 改変、の順序へ変更。
Phase 3b Step 1 で **N=28 が np=1 OMP=16 / peak 43 GiB / 6 分で TwoPunctures 完走**
を確認 → N=28 本番路線が現実的になった。

---

## qc0-mclachlan smoke

**定義**: ET tutorial 標準 [qc0-mclachlan.par](Glossary-Numerical-Relativity#qc0--qc0-mclachlan)
を **cctk_itlast=10 + checkpoint 無効** で実行する Phase 3a の smoke run。

**実測** (np=8 × OMP=2, 2026-04-24, Kruskal release):

| 指標 | 値 |
| --- | --- |
| wall time | **26 分 17 秒** |
| CCTK total | 1575 秒 |
| TwoPunctures | 1352 秒 (85.8%) |
| Evolve (16 iter) | 100 秒 (6.4%) |
| 出力サイズ | 314 MB |
| peak メモリ | 約 42 GB (np=8 × ~5.3 GB) |

Evolution 完走、iteration 16 まで進行、全 8 ranks `Done.` でクリーン終了。

**到達した結論**: ET 本体 (Cactus / Carpet / TwoPunctures / ML_BSSN /
AHFinderDirect / QLM / Multipole) は本環境で問題なく動作する。

**ターゲット**: `make run-qc0-smoke` (定義は `makefiles/sim.mk`)

---

## GW150914 N=28 feasibility (Phase 3b Step 1)

**目的**: GW150914 本体 grid (N=28, D=10 M, スピン有り) の TwoPunctures が
本環境 (16 コア / 80 GB container) で完走するか実測。

**3 パターン スイープ実測** (`make sweep-gw150914-feasibility`):

| Config | Wall time | Peak mem | 完走 | 備考 |
| --- | --- | --- | --- | --- |
| **np=1 × OMP=16** | **6m22.685s** | **43.20 GiB** | ✅ | 安定動作 |
| np=2 × OMP=8 | 26m33.893s | 80.00 GiB | ⚠ Done. 後 kill | cleanup 時 OOM |
| np=4 × OMP=4 | 297m (!) | 80.00 GiB | ❌ Killed | OOM 後 mpirun ハング |

**仮説と真逆の結果**: np を増やすほどメモリが悪化し時間も激増する。

**理由**: TwoPunctures 後半の補間 + 初期解析出力で球面バッファが rank 複製されるため。
- `Multipole` (nradii=7, ntheta=120, nphi=240, l_max=8)
- `WeylScal4` curvI/J (refinement_levels={3,5} 全セル)
- `AHFinderDirect` surface interpolation
- `QuasiLocalMeasures` num_surfaces=3

これらが np 倍に複製されて 80 GB に到達。

**結論**: GW150914 N=28 は **np=1 × OMP=16 が最適**。qc0 smoke (np=8 × OMP=2) の
経験則は適用できない。

---

## .env / SIM_MPI_PROCS / SIM_OMP_THREADS

**定義**: 本プロジェクトの **マシン依存値**を `.env` (gitignore) に分離する仕組み。
`.env.example` (git 管理) がテンプレ、`.env` でローカル上書き。

**主要変数**:

| 変数 | 用途 | 推奨値 |
| --- | --- | --- |
| `SIM_OUTPUT_DIR` | シミュレーション出力先 (local SSD) | `${HOME}/gw150914-output` |
| `SIM_MPI_PROCS` | MPI rank 数 | qc0: 8 / GW150914: 1 |
| `SIM_OMP_THREADS` | OpenMP スレッド数 | qc0: 2 / GW150914: 16 |
| `USER_UID` / `USER_GID` | bind mount パーミッション一致 | `id -u` / `id -g` |
| `MAKE_PARALLEL` | Cactus ビルド並列度 | 8 |

**設計原則**:
- Makefile に **マジックナンバーを書かない** (`-np 8` をハードコードしない)
- `.env.example` がワークロード別の推奨値ガイダンスを提供
- `sim.mk` は `?=` で安全フォールバック (np=4 OMP=1) のみ保持

---

## Level 1 / Level 2 / Level 3 テスト階層

**定義**: pytest の marker で分けた本プロジェクトのテスト階層。

| Level | Marker | 内容 | 時間 | 依存 |
| --- | --- | --- | --- | --- |
| 1 | `smoke` | rpar → par 生成パイプライン (純 Python) | < 1 秒 | Python のみ |
| 2 | `short` | cactus_sim で TwoPunctures 初期データまで | 6 分 18 秒 | Docker + Cactus |
| 3 | (Phase 3) | 短時間時空進化 (16 iter) | 10〜30 分 | 同上 |

**設計判断**:
- Level 1 はホストでも `make test-host-smoke` で動作（CI 化可能）
- Level 2 は `cactus_sim` / `mpirun` 不在で自動 skip（`is_cactus_available` fixture）
- テストは常に `pytest tmp_path` で独立、`simulations/` 本番出力を汚染しない

---

## apply_overrides (parfile 上書き機構)

**定義**: 生成済み `.par` ファイルの既存パラメータを正規表現で書き換え、
存在しないキーは末尾に追記する仕組み。`tests/helpers/parfile.py` に実装。

**正規表現**:
```python
pattern = re.compile(
    r"^(\s*)([A-Za-z0-9_:\[\]]+)(\s*=\s*)[^\r\n]*$",
    re.MULTILINE,
)
```

**用途**:
- Level 2: `Cactus::cctk_itlast = 0` で TwoPunctures のみ実行
- Phase 3a smoke: checkpoint 無効化 5 パラメータ
- Phase 3b feasibility: `cctk_itlast = 16` 等

**設計原則**: rpar 原本は改変せず、生成後の `.par` に対してのみ overrides 適用。
上流 ET 著作物との分離。

---

## fetch-parfile / sha256 sidecar

**定義**: GW150914.rpar / qc0-mclachlan.par を Bitbucket から取得し、
**sha256 sidecar** (`*.sha256` ファイル) で整合性検証する仕組み。

**理由**:
- rpar は **git 管理外**（上流 Einstein Toolkit 著作物の尊重）
- ハッシュを Makefile 直書きすると秘密検知ツールの誤検知 → sidecar 方式
- `sha256sum -c` 標準フォーマットで照合

**ターゲット**:
- `make fetch-parfile` / `make verify-parfile` / `make refetch-parfile` (GW150914)
- `make fetch-qc0` / `make verify-qc0` / `make refetch-qc0` (qc0)

---

## SIM_OUTPUT_DIR (出力先) の選定

**定義**: シミュレーション出力ディレクトリ。`.env` で指定。

**選定基準**:
- **NAS 不可**: I/O が重く HDF5 書き込みボトルネックになる
- **採用**: ローカル SSD `/home/ew-s-sasaki-beacon/gw150914-output`
- 物理デバイス: `/dev/nvme0n1p5` (空き 1.2 TB)

**git 配置との分離**: プロジェクトソースは NAS (`/mnt/nas/Projects/...`)、
出力は local SSD。`docker-compose.yml` で別 volume として bind mount。

---

## Issue ベースのタスク管理

**定義**: Phase 単位で 1 GitHub Issue を作成し、Issue 内チェックリストで
詳細サブタスクを管理。

| # | Phase | 状態 |
| --- | --- | --- |
| [#1](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/1) | Phase 1: Docker 環境構築 | ✅ クローズ |
| [#2](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/2) | Phase 2: parfile 取得・テスト基盤 | ✅ クローズ |
| [#10](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/10) | Phase 3a: qc0-mclachlan feasibility | ✅ クローズ |
| [#9](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9) | Phase 3b: N=28 / N=16 feasibility | 🚧 進行中 |
| [#3](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/3) | Phase 3c: GW150914 本番実行 | ⏳ 未着手 |
| [#4](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/4) | Phase 4: 軌道・波形プロット | ⏳ 未着手 |
| [#5](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/5) | Phase 5: 3D 可視化 (オプション) | ⏳ 未着手 |

**ラベル**: `phase:1` 〜 `phase:5` (色分け)

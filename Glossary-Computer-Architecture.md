# 用語集: 計算機アーキテクチャ・並列計算

[← Home に戻る](Home)

本ページでは、Einstein Toolkit を動作させる計算環境側 (MPI / OpenMP / HDF5 /
Docker / メモリ / NUMA など) の用語をまとめる。本プロジェクトで実際に踏んだ
落とし穴を中心に説明する。

---

## MPI (Message Passing Interface)

**定義**: 分散メモリ並列計算の標準 API。プロセス間通信プリミティブ
(`MPI_Send`, `MPI_Recv`, `MPI_Allreduce`, ...) を提供。実装は複数あり、
代表的なのが **MPICH** と **Open MPI**。

**本プロジェクトでの基本指針**: 1 ノード 16 コアのため **コンテナ内で MPI を完結**
させる（ホスト側 MPI + 複数コンテナの構成は不採用）。

### MPI: MPICH vs Open MPI

| 項目 | MPICH | Open MPI |
| --- | --- | --- |
| 起動コマンド | `mpirun.mpich` (or `mpirun`) | `mpirun.openmpi` |
| HDF5 連携パッケージ | `libhdf5-mpich-dev` | `libhdf5-openmpi-dev` |
| ABI | 互換性無し（同一バイナリで切替不可） | 同左 |

**本プロジェクトの選択**: **MPICH** を採用。理由:
- 公式 jupyter-et の `base.docker` が MPICH を採用
- HDF5 (`libhdf5_mpich.so.103`) や ADIOS2 が MPICH ABI でビルドされる
- Open MPI で起動すると **シンボル衝突や I/O 不整合**

**罠**: Ubuntu の `libscalapack-mpi-dev` パッケージが Open MPI を依存に引き込み、
`update-alternatives` の auto モードでは Open MPI が選択される。Dockerfile 末尾で:

```dockerfile
RUN update-alternatives --set mpi    /usr/bin/mpicc.mpich && \
    update-alternatives --set mpirun /usr/bin/mpirun.mpich
```

で明示固定済み。

---

## OpenMP / OMP_NUM_THREADS

**定義**: 共有メモリ並列の標準 API。`#pragma omp parallel` でスレッド並列化。
環境変数 `OMP_NUM_THREADS` でスレッド数を制御。

**本プロジェクトでの登場場面**: Cactus は OpenMP 対応ビルドのため、
**`OMP_NUM_THREADS` 未指定だと全コアをスレッド使用**してしまう。
`mpirun -np N` と掛け合わせると **N² スレッド**で oversubscription 発生。

### 必ず明示指定

```bash
mpirun -np $(SIM_MPI_PROCS) -genv OMP_NUM_THREADS $(SIM_OMP_THREADS) cactus_sim ...
```

`makefiles/sim.mk` で `-genv OMP_NUM_THREADS` を必ず付与する設計。

### 16 コア環境の推奨値（実測ベース）

| ワークロード | np | OMP | 根拠 |
| --- | --- | --- | --- |
| qc0 smoke (Phase 3a) | 8 | 2 | 26 分で完走、~42 GB |
| GW150914 N=28 (Phase 3b) | **1** | **16** | TwoPunctures が OpenMP 主体、np 増でメモリ複製悪化 |
| 本番 GW150914 (Phase 3c) | 1 | 16 | 暫定、checkpoint 実装後再評価 |

**重要**: qc0 と GW150914 で最適 np が逆転する。GW150914 は Multipole/WeylScal4/QLM の
球面バッファが rank 複製されるため np を上げると線形にメモリ悪化。

---

## Oversubscription

**定義**: 物理コア数より多くのスレッド/プロセスを起動した状態。コンテキストスイッチが
頻発し、計算は進まずロードアベレージだけ跳ね上がる。

**本プロジェクトでの実例**: 
- np=16 で OMP_NUM_THREADS 未指定 → 16 × 16 = **256 スレッド**競合
- load avg 241、bicgstab iter 0 で停滞、TwoPunctures が完了せず

---

## HDF5 (Hierarchical Data Format 5)

**定義**: 大規模科学データ用のファイルフォーマット + ライブラリ。
MPI 環境では **serial HDF5** (各 rank が独立ファイル) と
**parallel HDF5** (全 rank が単一ファイルを MPI-IO 経由で書く) の 2 モードがある。

**本プロジェクトでの登場場面**:
- ET の出力フォーマットの第一選択
- バージョン: 1.10.4 (`libhdf5-mpich-dev` 付属)
- `ldd cactus_sim` で `libhdf5_mpich.so.103` がリンクされていることを確認

### HDF5 file locking

**症状**: 複数 MPI rank が同一 checkpoint ファイルに `H5Fcreate` を試みて
**POSIX advisory lock 衝突**:

```
H5FD_sec2_lock: errno=11 'Resource temporarily unavailable'
```

**条件**:
- 出力先が local SSD (ext3) でも発生 → **NFS は無関係**
- `HDF5_USE_FILE_LOCKING=FALSE` 環境変数は **通常 I/O には効くが checkpoint 経路では不十分**
- 通常の evolution 出力 (`admbase-curv.h5` 等) は成功、checkpoint 創設のみ失敗

**Phase 3a での回避**: checkpoint 完全無効化（5 パラメータ）

```
IO::checkpoint_ID            = no
IOHDF5::checkpoint           = no
IO::checkpoint_every_walltime_hours = -1
IO::checkpoint_on_terminate  = no
IO::recover                  = no
```

**Phase 3c 本番での対応候補**:
- **CarpetIOHDF5 per-proc モード**: rank ごとに別ファイルに書く（ロック衝突回避、再構成時に統合）
- **parallel HDF5 (MPI-IO)**: 単一ファイルを MPI-IO で書く（HDF5 を `--enable-parallel` でリビルド要）
- **HDF5 1.10.5+ への upgrade**: `H5Fset_libver_bounds` 改善あり

---

## ABI 互換性 (Application Binary Interface)

**定義**: コンパイル済みバイナリ間のインターフェース互換性。シンボル名・呼出規約・
構造体レイアウトが一致しないとリンク・実行時に未定義動作。

**本プロジェクトでの登場場面**: MPI 実装間 (MPICH ⇄ Open MPI) と HDF5 のリンク不整合。
Cactus が MPICH HDF5 を呼び出しているのに `mpirun` が Open MPI で起動すると、
`MPI_File_*` 関数が Open MPI 側の実装を呼び未定義動作。

---

## update-alternatives

**定義**: Debian/Ubuntu の **代替プログラム管理機構**。`/usr/bin/mpirun` のような
シンボリックリンクを `update-alternatives` データベースで切替える。

**本プロジェクトでの登場場面**:
- `auto` モード: 優先度の高い実装が自動選択される
- `manual` モード（`--set`）: 明示固定
- 本プロジェクトでは MPICH への手動切替が必須（[MPI: MPICH vs Open MPI](#mpi-mpich-vs-open-mpi)）

---

## Docker (BuildKit / multi-stage / bind mount)

**定義**:
- **Docker**: コンテナ仮想化プラットフォーム
- **BuildKit**: Docker の次世代ビルドエンジン。並列・キャッシュ効率向上
- **multi-stage build**: builder stage と runtime stage を分離してイメージサイズ削減
  （本プロジェクトでは ET の追加ライブラリが全て runtime 必要なので **single-stage 採用**）
- **bind mount**: ホストの特定ディレクトリをコンテナにマウント

**本プロジェクトでの主要オプション** (docker-compose.yml):

| 項目 | 値 | 理由 |
| --- | --- | --- |
| `shm_size` | `4gb` | MPICH 共有メモリ通信用（デフォルト 64 MB では不足） |
| `cpuset` | `0-15` | 物理コアに固定（NUMA 安定化） |
| `mem_limit` | `80g` | ホスト 93 GiB のうち 80 GB をコンテナに割当 |
| `USER_UID` / `USER_GID` | ビルド時 `--build-arg` | bind mount のパーミッション一致 |

---

## NUMA (Non-Uniform Memory Access)

**定義**: マルチソケット / マルチコア環境で、CPU と RAM の **物理距離** によって
アクセス速度が変わる構造。間違った cpu と memory の組合せは数倍遅くなる。

**本プロジェクトでの登場場面**:
- Intel Core Ultra 9 285H (16 物理コア) は単一ソケットだが、
  **P-core / E-core の異種混在**で性能特性が異なる
- `cpuset: 0-15` で全コア固定 → 安定性確保（性能は妥協）
- 将来クラスタ実行を考えるなら NUMA-aware な MPI binding を要検討

---

## SIMD / NSIMD

**定義**:
- **SIMD** (Single Instruction Multiple Data): 1 命令で複数データを処理する CPU 拡張
  (SSE2 / AVX / AVX-512)
- **NSIMD**: ET 追加ライブラリ。BSSN 内側ループの SIMD ベクトル化に使用。
  `nsimd 3.0.1` を SSE2 ターゲットでビルド

**本プロジェクトでの登場場面**:
- ML_BSSN の core kernel で利用
- AVX-512 対応 CPU なら NSIMD ターゲット変更で性能向上余地あり（未検証）

---

## ADIOS2

**定義**: Adaptable Input/Output System 2。HPC 向けの **stream + file 両対応** I/O ライブラリ。
HDF5 より大規模並列に強いが、本プロジェクトでは ET 追加ライブラリの依存として
ビルドのみ（出力には未使用）。

---

## openPMD-api

**定義**: 粒子シミュレーション・場の量を統一スキーマで扱うメタデータ標準とそのライブラリ。
ET 追加ライブラリの依存。

---

## AMReX (CarpetX 系)

**定義**: Block-structured AMR フレームワーク。Cactus 旧来の Carpet を置き換える
**CarpetX** が AMReX をバックエンドに使用。

**本プロジェクトでの登場場面**:
- Dockerfile に AMReX 23.05 を含めているが、本プロジェクトの GW150914 / qc0 parfile は
  **Carpet 旧来版**を使用しており CarpetX は未起動
- 将来 CarpetX 移行する場合に備えてビルドだけしてある

---

## yaml-cpp / Silo / ssht

**定義**:
- **yaml-cpp 0.6.3**: YAML パーサ（一部 thorn が設定読み込みに使用）
- **Silo 4.11**: 可視化用フォーマット (VisIt 連携)
- **ssht 1.5.1**: スピン荷重球面調和関数 ライブラリ
  ([Multipole](Glossary-Einstein-Toolkit#multipole--nradii--l_max再掲et-設定として) で使用)

**本プロジェクトでの登場場面**: いずれも ET 追加ライブラリ。直接呼び出しは無い。

---

## POSIX file lock / advisory lock

**定義**: `fcntl(F_SETLK)` などで設定する **協調的ファイルロック**。
プロセス側が明示的にチェックしないと無視できる（強制ではない）。`errno=11`
(`EAGAIN` / `Resource temporarily unavailable`) は他プロセスが同じ region を
ロック中の意。

**本プロジェクトでの登場場面**: HDF5 1.10.4 が内部で advisory lock を使用し、
複数 MPI rank の同時 `H5Fcreate` で衝突 → [HDF5 file locking](#hdf5-file-locking)

---

## Memory limit / OOM kill / Swap

**定義**:
- **mem_limit**: cgroup によるコンテナメモリ上限
- **OOM (Out Of Memory) kill**: 上限超過時にカーネルがプロセスを SIGKILL
- **Swap**: メモリ不足時に SSD/HDD に退避するページング領域

**本プロジェクトでの実例**:
- np=4 × OMP=4 で TwoPunctures interpolate 時に 80 GiB 超 → rank 0 が OOM kill
- **MPICH の mpirun は子プロセスの SIGKILL を自動検出しない** → 残り rank が
  `MPI_Wait` で無限停止 → container mem 張り付き **5 時間ハング**
- **要対策**: Makefile に `timeout` コマンドでハード上限を設ける
  ([Phase 3b Step 1 申し送り](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/issues/9))

---

## Wall time / CPU time / core-hour

**定義**:
- **wall time**: 実時間（壁時計時間）
- **CPU time / user time**: 全コア合算の演算時間（並列化されていれば wall time × コア数 に近づく）
- **core-hour**: コア数 × wall time (hr)。HPC 計算リソースの標準単位

**本プロジェクトでの登場場面**:
- 公式 GW150914: 128 cores × 2.8 days = **8700 core-hour**
- 16 cores だと wall time 22 日換算 (理論値、I/O オーバーヘッド除く)
- qc0 smoke 実測: real 26m17s / user 50m59s（user > real なので並列化が効いている）

---

## /bin/sh vs /bin/bash (Make の SHELL)

**定義**: Debian/Ubuntu の `/bin/sh` は **dash** へのシンボリックリンク (POSIX sh)。
bash 拡張機能 (`${PIPESTATUS[0]}`, process substitution `<(...)` など) は使えない。

**本プロジェクトでの罠**:
- `Makefile` のデフォルト `SHELL = /bin/sh` で `${PIPESTATUS[0]}` が
  `Bad substitution` エラー → exit code 誤伝播
- **対応**: `makefiles/sim.mk` 冒頭に `SHELL := /bin/bash`
  ([Phase 3b コミット](https://github.com/s-sasaki-earthsea-wizard/gw150914-einstein-toolkit/commit/654ae51))

---

## sha256 sidecar による artifact 検証

**定義**: ハッシュ値を Makefile や script に直書きせず、隣接した `*.sha256` ファイルに
標準フォーマット (`<hash>  <filename>`) で保存し、`sha256sum -c` で照合するパターン。

**本プロジェクトでの登場場面**:
- `par/GW150914/GW150914.rpar.sha256` (git 管理)
- `par/qc0-mclachlan/qc0-mclachlan.par.sha256` (git 管理)
- **理由**: 40-64 桁 hex を Makefile 直書きすると **秘密検知ツールの誤検知**を招く

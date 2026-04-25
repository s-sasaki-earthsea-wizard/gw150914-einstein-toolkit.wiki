# HDF5 1.10.4 checkpoint における POSIX file lock 衝突問題

[← Home に戻る](Home) / [計算機アーキテクチャ用語集に戻る](Glossary-Computer-Architecture)

本ページは、Phase 3a (qc0-mclachlan smoke) で初めて踏み、Phase 3c (GW150914 N=16
本番) で正面から扱う必要がある **HDF5 checkpoint の同時書き込み失敗問題** を、
本プロジェクトに初めて触れる人でも追えるように一から解説する。

---

## TL;DR (急ぐ人向け)

- **症状**: 複数 MPI rank が同じ checkpoint ファイルを開こうとすると
  `H5FD_sec2_lock: errno=11 'Resource temporarily unavailable'` で
  シミュレーションが落ちる
- **原因**: HDF5 1.10 系がデフォルトで採用した「ファイルが他プロセスから
  開かれていないか」を確認するための `fcntl(F_SETLK)` が、MPI 並列で
  同一ファイルを複数 rank が開く構造と相性が悪い
- **`HDF5_USE_FILE_LOCKING=FALSE` だけでは Cactus checkpoint 経路で
  不十分**（後述）
- 本プロジェクトの暫定回避: Phase 3a/3b では checkpoint 完全無効化
- 本格対応 (Phase 3c): `np=1` 単一 rank 構成で発生しないか実測 → ダメなら
  per-proc / parallel HDF5 / HDF5 アップグレードのどれかへ

---

## 前提知識: 「ファイルロック」とは何か

複数のプロセスが同じファイルを同時に変更しようとすると、書き込みが交錯して
データが壊れる。これを防ぐ仕組みが **ファイルロック** であり、Linux/Unix では
2 種類ある。

### Mandatory lock (強制ロック)

カーネルが「あるプロセスがロック中なら他プロセスは絶対に書けない」を強制する。
古典的だが、Linux では **ほぼ使われない**（マウントオプション+特殊な権限ビット
が必要で実用上ほぼ無効）。

### Advisory lock (協調ロック) ← HDF5 が使うのはこっち

カーネルは **記録だけ** する。実際にロックを尊重するかは **アプリケーション
プログラマの責任**。「他が書いてるかどうかを聞きに行ってから書く」という
紳士協定で動く。

**設定 API**:

```c
struct flock fl = { .l_type = F_WRLCK, .l_whence = SEEK_SET, .l_start = 0, .l_len = 0 };
fcntl(fd, F_SETLK, &fl);  // ノンブロッキング: 取れなければ即エラー
fcntl(fd, F_SETLKW, &fl); // ブロッキング: 取れるまで待つ
```

`F_SETLK` で取れなかった時のエラーが **`errno=11 EAGAIN
'Resource temporarily unavailable'`** であり、これがそのまま HDF5 の
エラーメッセージに出てくる。

### Advisory lock のスコープ

- **プロセス単位**: 同一プロセス内の複数 fd がロック取得しても衝突しない
- **アクセス相手は inode**: シンボリックリンクや bind mount 越しでも
  同じ inode を指していれば同じロック対象
- ファイルシステムによって挙動が違う:
  - ext3/ext4/xfs: 動く
  - 古い NFSv2/v3: ロック転送が壊れていることがある
  - tmpfs: 動く
  - **Lustre / GPFS の一部設定**: 性能のためにロックを潰している場合あり

→ 本プロジェクトは Docker の **bind mount された ext3 SSD** に書いており、
ファイルシステム側はロックを正しくサポートしている。問題は「ロックが
正しく機能しているからこそ衝突する」側にある。

---

## なぜ HDF5 はファイルロックを使うのか

HDF5 1.10 で追加された **SWMR (Single-Writer Multi-Reader) モード** を
正しく動かすために、ライブラリが内部で advisory lock を取得するように
なった。具体的には:

- **書き込みオープン (`H5Fopen` with `H5F_ACC_RDWR` or `H5Fcreate`)**:
  排他ロック (`F_WRLCK`) を取る
- **読み込みオープン (`H5Fopen` with `H5F_ACC_RDONLY`)**:
  共有ロック (`F_RDLCK`) を取る
- **目的**: 別プロセスが同時に書き込み中のファイルを、安全でない設定で
  読み出してデータ破損を観測することを防ぐ

詳細: [HDF5 1.10 Release Notes - File Locking](https://docs.hdfgroup.org/archive/support/HDF5/docNewFeatures/SWMR/HDF5_SWMR_Users_Guide.pdf)

### MPI 並列との相性問題

HDF5 のロック設計は **「同じファイルを複数プロセスが同時に書くのは想定外」**
という前提に立っている。ところが Cactus / CarpetIOHDF5 の checkpoint 機構は、
デフォルトでは:

```
checkpoint.chkpt.it_100.h5     ← 全 rank が同じファイルに書く
```

という single-file モードを取りうる。すると:

```
[時刻 T0] rank 0  が H5Fcreate("checkpoint.chkpt.it_100.h5") → 排他ロック取得
[時刻 T1] rank 1  が同じファイルを H5Fcreate → fcntl(F_SETLK) で EAGAIN
                                              ↓
                                     H5FD_sec2_lock failure → abort
```

これが本プロジェクトで Phase 3a 以降 ずっと「checkpoint だけが落ちる」
事象の正体である。

---

## なぜ `HDF5_USE_FILE_LOCKING=FALSE` で済まないのか

HDF5 1.10.1 以降、環境変数 `HDF5_USE_FILE_LOCKING=FALSE` で**「HDF5 ライブラリが
内部で取得する fcntl ロック」を無効化**できる。これは普通の I/O では効く。

実際、本プロジェクトでは evolution 出力 (`admbase-curv.h5` など) は
`HDF5_USE_FILE_LOCKING=FALSE` 設定下で **問題なく書けている**。
失敗するのは checkpoint だけ。

### Cactus checkpoint 経路は別系統

Cactus の **CarpetIOHDF5 thorn** は HDF5 への書き込みを一段ラップしており、
checkpoint 専用の追加ロック処理を持つ可能性がある (要ソース追跡)。
さらに ET 推奨ビルドでは内部的に `H5Pset_libver_bounds` などの設定が
入っており、そこで再度ロックが取られる経路がある。

実観測:

| 出力種別 | 経路 | `HDF5_USE_FILE_LOCKING=FALSE` 効果 |
|---|---|---|
| 通常 evolution 出力 (`.h5`) | CarpetIOHDF5 通常 path | ✅ ロック無効化が効く |
| checkpoint 出力 | CarpetIOHDF5 checkpoint path | ❌ ロック衝突が依然発生 |

つまり「HDF5 自体は fcntl を投げないが、Cactus 側か OS のキャッシュ層で
何らかのファイル整合性チェックが走っている」可能性が高い。
**Phase 3c-1 でこの根本原因の追跡を本格化する**。

---

## 本プロジェクトでの実観測 (Phase 3a, qc0-mclachlan smoke)

### 環境
- Ubuntu 20.04 ベース Docker コンテナ
- HDF5 1.10.4 (`libhdf5-mpich-dev` Ubuntu パッケージ版)
- MPICH 3.3.2
- 出力先: ホスト ext3 SSD の bind mount
- 並列度: np=8 × OMP=2 (= 16 コア使用)

### エラーログ実例

```
HDF5-DIAG: Error detected in HDF5 (1.10.4) MPI-process 0:
  #000: H5F.c line 444 in H5Fcreate(): unable to create file
  #001: H5Fint.c line 1532 in H5F__create(): unable to open file
  #002: H5Fint.c line 1738 in H5F_open(): unable to lock the file
  #003: H5FD.c line 1690 in H5FD_lock(): driver lock request failed
  #004: H5FDsec2.c line 941 in H5FD_sec2_lock():
        unable to lock file, errno = 11,
        error message = 'Resource temporarily unavailable'
```

`errno = 11` = `EAGAIN` = 別プロセスが同じ inode に対する write lock を
保持中、というメッセージ。

### Phase 3a での暫定回避策

5 つの checkpoint 関連パラメータを全て off:

```ini
IO::checkpoint_ID                   = "no"
IO::checkpoint_every                = -1
IO::checkpoint_on_terminate         = "no"
IOHDF5::checkpoint                  = "no"
IO::checkpoint_every_walltime_hours = -1
```

これで smoke run (cctk_itlast=10、約 26 分) は完走した。
ただし当然ながら **長時間 run の途中再開はできない**。

---

## Phase 3c で踏みうるシナリオと対応策

### 仮説 A: np=1 構成なら衝突しない

**根拠**: Phase 3b-i 実測で GW150914 N=28 / N=16 とも `np=1 × OMP=16`
が安定（np>=2 で OOM）と判明。並列度を上げないなら同時 `H5Fcreate`
が起こらず、ロック衝突も原理上ない。

**Phase 3c-1 はこの仮説の検証**。
具体的には N=16 + np=1 + checkpoint 有効化で 2 時間 walltime + on-terminate
の 2 経路でチェックポイントを書き、続いて recover で読めるかを確認する。

### 仮説 B: np=1 でも fork されたヘルパが衝突する

CarpetIOHDF5 が rank 0 内で I/O thread を立てる、あるいは MPI プログラムが
`MPI_File_open` で内部的に複数 fd を開ける場合、単一 rank でも複数 fd が
同じ inode を指して衝突しうる。仮説 A が破れたらここを疑う。

### 対応策の比較

| 方法 | 仕組み | コスト | 副作用 |
|---|---|---|---|
| **per-proc 出力** | rank ごとに `*.proc0.h5`, `*.proc1.h5` … と分割 | 設定変更のみ | ファイル数が増え、recover 時の再構成が必要 |
| **parallel HDF5** | 全 rank が単一ファイルに MPI-IO 経由で書く (collective I/O) | HDF5 の `--enable-parallel` 再ビルドが必要 | 性能◎、ただしビルド要件が増える |
| **HDF5 1.10.5+ アップグレード** | `H5Fset_libver_bounds` のロック挙動が改善 | Ubuntu 20.04 ではパッケージ無し、ソースビルド要 | 互換性検証コスト |
| **ファイルロック完全無効化** | tmpfs に書く / `HDF5_USE_FILE_LOCKING=FALSE` + Cactus 側パッチ | 簡易だが副作用大 | データ破損リスク |

本プロジェクトの優先順位:

1. **np=1 で何もせずに動くか** (Phase 3c-1)
2. ダメなら **per-proc モード** へ移行 (`IO::out_mode = "proc"`,
   `CarpetIOHDF5::one_file_per_group = "yes"` など)
3. それでもダメなら **parallel HDF5 ビルド** を検討

---

## 関連参照

### コード位置
- HDF5 内部 lock 実装: `src/H5FDsec2.c::H5FD_sec2_lock`
  ([Github mirror](https://github.com/HDFGroup/hdf5/blob/hdf5-1_10_4/src/H5FDsec2.c#L900))
- CarpetIOHDF5 checkpoint thorn: `arrangements/Carpet/CarpetIOHDF5/src/CheckpointRecover.cc`

### プロジェクト内の関連パラメータ・スクリプト
- `scripts/generate_qc0_smoke_parfile.py` — Phase 3a で checkpoint 全 off
- `scripts/generate_gw150914_n16_parfile.py` — Phase 3b-ii で同様に off
- `scripts/generate_gw150914_n16_checkpoint_test_parfile.py` — Phase 3c-1
  で checkpoint 有効化 (本問題の解決可否を検証)

### セッションノート
- Phase 3a: `.claude-notes/2026-04-24_phase3a-qc0-feasibility.md`
- Phase 3c-1: `.claude-notes/2026-04-25_phase3c-checkpoint-test.md` (作成予定)

### 用語集の関連節
- [HDF5 (Hierarchical Data Format 5)](Glossary-Computer-Architecture#hdf5-hierarchical-data-format-5)
- [POSIX file lock / advisory lock](Glossary-Computer-Architecture#posix-file-lock--advisory-lock)
- [MPI: MPICH vs Open MPI](Glossary-Computer-Architecture#mpi-mpich-vs-open-mpi)

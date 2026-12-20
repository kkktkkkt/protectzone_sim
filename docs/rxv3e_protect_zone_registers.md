# RXv3e コア Protect Zone 関連レジスタ・ビット仕様 学習ガイド

## 1. 対象と前提

この資料は RXv3e CPU コアの Protect Zone に関わるレジスタ、ビットフィールド、ベクタテーブル、遷移命令の仕様を図表で整理した学習用メモです。

- 主な出典: RXファミリ RXv3e 命令セットアーキテクチャ（R01US0745JJ0101 Rev.1.01、以降 `RXv3e SM`）第1章・第3章・第5章
- 補足出典: RX74M グループ ユーザーズマニュアル ハードウェア編（R01UH1055JJ0110 Rev.1.10、以降 `RX74M UM`）第2章（レジスタ退避バンク容量・倍精度 FPU 搭載有無）
- 対象範囲: 主に CPU コア仕様を扱います。バス側のアクセス制御やセキュリティ例外要因レジスタ（SAU など）は製品固有仕様のため、ここでは扱いません。

## 2. Protect Zone の 3 ワールド構造

RXv3e の CPU コアはワールドと呼ぶ 3 つのセキュリティ状態を持ちます。各ワールドはワールド ID（`WID.WID[1:0]`）で区別されます。リセット解除後の実行ワールドは Root ワールドです。

```mermaid
stateDiagram-v2
    direction LR
    state "Root ワールド (WID=00b)" as Root
    state "Non-secure ワールド (WID=10b)" as NS
    state "Secure ワールド (WID=01b)" as S

    [*] --> Root: リセット (FFFFFFFCh)
    NS --> Root: TRCALL / 遷移割込・NMI / セキュア例外
    Root --> NS: TRRTE
    S --> Root: TRCALL / 遷移割込・NMI / セキュア例外
    Root --> S: TRRTE

    note right of Root
        Secure と Non-secure の
        直接遷移は不可（必ず Root 経由）
    end note
```

Secure ワールドと Non-secure ワールドの間は直接遷移できません。必ず Root ワールドを経由します。Protect Zone を意識せず Root ワールドだけを動かす構成は Flat-Project と呼ばれます。

| ワールド | `WID.WID` | アクセスできるリソース | 割込優先レベル（IPR）上限 | 主な役割 |
|---|---:|---|---:|---|
| Root | `00b`（0） | Root、Secure、Non-secure | 1〜31 | リセット起点、ワールド遷移制御 |
| Secure | `01b`（1） | Secure、Non-secure | 1〜31 | セキュアな処理・サービス実行 |
| Non-secure | `10b`（2） | Non-secure のみ | 1〜15 | 通常アプリケーション・OS 実行 |

高速割り込みは Flat-Project でのみ使用できます。

## 3. CPU レジスタ全体マップとバンキング

RXv3e の CPU コアは汎用レジスタ 16 本、制御レジスタ 15 本、DSP 用アキュムレータ 2 本を備えます。このうち制御レジスタ 6 本だけがハードウェアでワールド別に 3 実体（`_TR` / `_S` / `_NS`）へ分離されます。

```mermaid
flowchart TB
    %% バンキング / 単一実体 / データ演算の3区分
    subgraph BANKED["バンキング制御レジスタ（HW分離: 6本 x 3実体 _TR/_S/_NS）"]
        direction LR
        B1["ISP (CR10)"]:::banked
        B2["INTB (CR12)"]:::banked
        B3["EXTB (CR13)"]:::banked
        B4["BPC (CR9)"]:::banked
        B5["BPSW (CR8)"]:::banked
        B6["IVC (CR5)"]:::banked
    end
    subgraph SINGLE["単一実体 制御レジスタ（9本）"]
        direction LR
        subgraph S_ALL["全ワールド共有"]
            direction LR
            S1["PSW (CR0)"]:::shared
            S2["PC (CR1)"]:::shared
            S3["USP (CR2)"]:::shared
            S4["FPSW (CR3)"]:::shared
        end
        subgraph S_PZ["Protect Zone 制御・専用レジスタ"]
            direction LR
            S5["WID (CR15 / 変更はRoot・一部R)"]:::wid
            S6["WPRI (CR14 / Root・S)"]:::rootonly
            S7["TRCTB (CR14 / Root専用)"]:::rootonly
            S8["WINTB (CR15 / Root専用)"]:::rootonly
            S9["FINTV (CR11 / Root専用)"]:::rootonly
        end
    end
    subgraph DATA["データ・演算レジスタ（全ワールド共有）"]
        direction LR
        D1["汎用 R0(SP)〜R15"]:::data
        D2["ACC0 / ACC1 (72bit)"]:::data
        D3["倍精度FPU: DR0〜15 / DPSW / DCMR / DECNT / DEPC"]:::fpu
    end

    classDef banked fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef shared fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef wid fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef rootonly fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef data fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef fpu fill:#ffedd5,stroke:#c2410c,color:#7c2d12
```

### 3.1 制御レジスタ 15 本の一覧

出典: `RXv3e SM` §1.3.2、§1.3.2.1 表 1.1

| CR 番号 | レジスタ | 幅 | 実体数 | リセット後の値 | 概要 |
|---:|---|---:|---|---|---|
| 0 | `PSW` | 32 | 1 | `0000_0000h` | プロセッサステータスワード（`IPL`、`PM`、`U`、`I`、フラグ） |
| 1 | `PC` | 32 | 1 | `*(FFFFFFFCh)` | プログラムカウンタ |
| 2 | `USP` | 32 | 1 | `0000_0000h` | ユーザスタックポインタ（`PSW.U=1` 時に使用） |
| 3 | `FPSW` | 32 | 1 | `0000_0100h` | 単精度浮動小数点ステータスワード（`DN=1`） |
| 5 | `IVC` | 32 | 3 | `0000_0000h` | 割り込みベクタ制御レジスタ（`EXCSE`、`NSIC`、`UIR`、`BWINM`） |
| 8 | `BPSW` | 32 | 3 | 不定 | バックアップ PSW（高速割り込み用） |
| 9 | `BPC` | 32 | 3 | 不定 | バックアップ PC（高速割り込み用） |
| 10 | `ISP` | 32 | 3 | `0000_0000h` | 割り込みスタックポインタ（`PSW.U=0` 時に使用） |
| 11 | `FINTV` | 32 | 1 | 不定 | 高速割り込みベクタレジスタ（Root のみアクセス可） |
| 12 | `INTB` | 32 | 3 | 不定 | 割り込みベクタテーブル先頭番地 |
| 13 | `EXTB` | 32 | 3 | `_TR`/`_S`: `FFFF_FF80h`<br>`_NS`: `7FFF_FF80h` | 例外ベクタテーブル先頭番地 |
| 14 | `WPRI` | 32 | 1 | `0000_0000h` | ワールド共通プロセッサ割り込み優先レベル |
| 14 | `TRCTB` | 32 | 1 | `8000_0000h` | ルートコールベクタテーブル先頭番地（`TRMVTC`/`TRMVFC` 専用） |
| 15 | `WID` | 32 | 1 | `0000_0000h` | ワールド ID レジスタ（`BWI`、`BITW`、`BWID`、`WID`） |
| 15 | `WINTB` | 32 | 1 | `8000_0000h` | ワールド遷移割り込みベクタテーブル先頭番地（`TRMVTC`/`TRMVFC` 専用） |

同じ CR 番号（14 と 15）が 2 本ずつ割り当てられていますが、命令群が異なります。`WPRI` と `WID` は `MVTC`/`MVFC` 系で、`TRCTB` と `WINTB` は `TRMVTC`/`TRMVFC` で操作します。

注記で `_TR` / `_S` / `_NS` を省略した場合は、現在実行中のワールドの実体を指します。

## 4. 制御レジスタのアクセス制限

`RXv3e SM` 表 1.1 に基づくアクセス権限の一覧です。

- 命令群 1: `TRMVTC` / `TRMVFC`
- 命令群 2: `MVTC` / `MVFC` / `PUSHC` / `POPC`
- 記号: `○` = リード・ライト可能、`R` = リードのみ（ライト不可）、`—` = アクセス不可

| 制御レジスタ | CR | 命令群 1<br>Root SV | 命令群 2<br>Root SV | 命令群 2<br>Root User | 命令群 2<br>Secure SV | 命令群 2<br>Secure User | 命令群 2<br>NS SV | 命令群 2<br>NS User |
|---|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `PSW` | 0 | — | ○（注1） | ○（注1） | ○（注1） | ○（注1） | ○（注1, 2） | ○（注1, 2） |
| `PC` | 1 | — | R | R | R | R | R | R |
| `USP` | 2 | — | ○ | ○ | ○ | ○ | ○ | ○ |
| `FPSW` | 3 | — | ○ | ○ | ○ | ○ | ○ | ○ |
| `IVC_TR` | 5 | ○ | ○ | R | — | — | — | — |
| `IVC_S` | 5 | ○ | — | — | R（注3） | R（注3） | — | — |
| `IVC_NS` | 5 | ○ | — | — | — | — | R（注3） | R（注3） |
| `BPSW_TR` | 8 | ○ | ○ | R | — | — | — | — |
| `BPSW_S` | 8 | ○ | — | — | ○ | R | — | — |
| `BPSW_NS` | 8 | ○（注4） | — | — | — | — | ○（注4） | R |
| `BPC_TR` | 9 | ○ | ○ | R | — | — | — | — |
| `BPC_S` | 9 | ○ | — | — | ○ | R | — | — |
| `BPC_NS` | 9 | ○ | — | — | — | — | ○ | R |
| `ISP_TR` | 10 | ○ | ○ | R | — | — | — | — |
| `ISP_S` | 10 | ○ | — | — | ○ | R | — | — |
| `ISP_NS` | 10 | ○ | — | — | — | — | ○ | R |
| `FINTV` | 11 | — | ○ | R | — | — | — | — |
| `INTB_TR` | 12 | ○ | ○ | R | — | — | — | — |
| `INTB_S` | 12 | ○ | — | — | ○ | R | — | — |
| `INTB_NS` | 12 | ○ | — | — | — | — | ○ | R |
| `EXTB_TR` | 13 | ○ | ○ | R | — | — | — | — |
| `EXTB_S` | 13 | ○ | — | — | ○ | R | — | — |
| `EXTB_NS` | 13 | ○ | — | — | — | — | ○ | R |
| `WPRI` | 14 | — | ○ | R | ○ | R | — | — |
| `TRCTB` | 14 | ○ | — | — | — | — | — | — |
| `WID` | 15 | — | ○（注5） | R | R（注5） | R（注5） | R（注5） | R（注5） |
| `WINTB` | 15 | ○ | — | — | — | — | — | — |

表内の注記は次のとおりです。

- 注 1: `MVTC` / `POPC` による `PSW.PM` への書き込みは無視されます。ユーザモードでは `IPL[4:0]`、`PM`、`U`、`I` への書き込みも無視されます（`MVTIPL` を実行すると特権命令例外が発生します）。
- 注 2: Non-secure ワールドで `MVTC` / `POPC` / `MVTIPL` により `PSW.IPL[4:0]` を書き込むと、`IPL[4]`（b28）には常に `0` が書き込まれます。
- 注 3: `IVC_S` と `IVC_NS` では、`EXCSE`（b28）と `NSIC`（b24）を読むと `0` が返ります。
- 注 4: `BPSW_NS` の b28 は書き込み値に関わらず `0` になります（`TRMVTC` 経由も同じです）。
- 注 5: `WID` のうちライト可能なのは `BWID[1:0]` だけです。Secure / Non-secure ワールドで `WID.BWID[1:0]` を読むと `0` が返ります。

アクセス制限を満たさない場合の振る舞いは、命令群によって異なります。

| 命令群 | 条件違反時のリード | 条件違反時のライト |
|---|---|---|
| 命令群 2（`MVTC` / `MVFC` / `PUSHC` / `POPC`） | `0` が読める | 書き込みは行われない |
| 命令群 1（`TRMVTC` / `TRMVFC`） | Root 以外: 未定義命令例外<br>Root ユーザモード: 特権命令例外 | 同左 |

`MVTC` / `MVFC` / `PUSHC` / `POPC` でバンキングレジスタを指定しても、他のワールドの実体にはアクセスできません。Root ワールドで `TRMVTC` / `TRMVFC` を使い、`WID.BWID` で対象ワールドを選択します。

## 5. Protect Zone 関連レジスタのビット仕様

### 5.1 WID（ワールド ID レジスタ / CR15）

出典: `RXv3e SM` §1.3.2.12

```text
b31  b30 ─────────────────────────── b18  b17  b16
+---+------------------------------------+----+----+
|BWI|             — (予約:0)              |  BITW  |
+---+------------------------------------+----+----+
  0   0  0  0  0  0  0  0  0  0  0  0  0   0    0     ← リセット後の値

b15 ───────────── b10  b9   b8  b7 ───────────── b2  b1   b0
+--------------------+----+----+--------------------+----+----+
|     — (予約:0)      |  BWID  |     — (予約:0)      |   WID  |
+--------------------+----+----+--------------------+----+----+
  0  0  0  0  0  0     0    0    0  0  0  0  0  0     0    0  ← リセット後の値
```

| ビット | シンボル | ビット名 | R/W | 機能と値 |
|---|---|---|---|---|
| b31 | `BWI` | バックアップワールド遷移元割り込み許可ビット | R | 無条件トラップ（ワールド遷移受付）時の遷移元の `PSW.I` を保持 |
| b30–b18 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b17–b16 | `BITW[1:0]` | バックアップワールド遷移先ワールド ID | R | ワールド遷移受付された割り込み・NMI の宛先ワールド ID を保持 |
| b15–b10 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b9–b8 | `BWID[1:0]` | バックアップワールド ID | R/W（注） | Root 遷移時に退避した遷移元ワールド ID を保持。`TRMVFC`/`TRMVTC` の対象選択と `TRRTE` の復帰先に使用 |
| b7–b2 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b1–b0 | `WID[1:0]` | ワールド ID | R | 現在実行中のワールド ID（`00b`: Root、`01b`: Secure、`10b`: Non-secure） |

注: `BWID[1:0]` は Root スーパバイザモードでのみ変更できます。Secure / Non-secure ワールドで `BWID[1:0]` を読むと `0` が返ります。

`TRRTE` 命令を実行すると、`WID.WID = WID.BWID` が実行されたあと、`BWID`・`BITW`・`BWI` はすべて `0` にクリアされます。

### 5.2 IVC（割り込みベクタ制御レジスタ / CR5 / 3 実体）

出典: `RXv3e SM` §1.3.2.11

```text
b31 ─ b29  b28   b27 ─ b25  b24   b23 ─────────── b18  b17  b16
+--------+------+---------+------+--------------------+----+----+
| — (0)  |EXCSE |  — (0)  | NSIC |       — (0)        |   UIR   |
+--------+------+---------+------+--------------------+----+----+
  0 0 0     0     0  0  0    0     0  0  0  0  0  0     0    0   ← リセット後の値

b15 ───────────────────────────── b8  b7 ─────────────────── b0
+------------------------------------+-------------------------+
|             — (予約:0)              |        BWINM[7:0]       |
+------------------------------------+-------------------------+
  0  0  0  0  0  0  0  0               0  0  0  0  0  0  0  0    ← リセット後の値
```

| ビット | シンボル | ビット名 | R/W | 機能と値 |
|---|---|---|---|---|
| b31–b29 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b28 | `EXCSE` | ハードウェア前処理中セキュア例外検出ビット | R/W（注） | `0`: 発生なし / `1`: ハードウェア前処理中にセキュア例外が発生（`TRRTE` による復帰は不可） |
| b27–b25 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b24 | `NSIC` | ノンセキュア割り込み許可制御ビット | R/W（注） | `0`: NS で `PSW.I=0` なら全割込禁止 / `1`: NS で `PSW.I=0` でも優先レベル 16 以上は許可 |
| b23–b18 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b17–b16 | `UIR[1:0]` | ソフトウェア割り込み制限ビット | R/W | ユーザモードでの `INT` 番号制限（下表参照）。スーパバイザモードでは無視 |
| b15–b8 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b7–b0 | `BWINM[7:0]` | バックアップワールド遷移割り込み要因番号 | R/W | ワールド遷移受付された割り込みのベクタ番号を保持 |

注: `EXCSE` と `NSIC` は `IVC_TR` だけが実体を持ち、`IVC_S` と `IVC_NS` では読むと `0` が返ります。また `IVC` の 3 実体はすべて Root スーパバイザモードでのみ変更できます。

`UIR[1:0]` の設定とユーザモード `INT` 命令の対応は次のとおりです。範囲外を指定して実行すると特権命令例外が発生します。

| `UIR[1:0]` | `INT #imm:8` | `INT Rs` |
|---|---|---|
| `00b` | 0〜255 番を指定可 | 0〜255 番を指定可 |
| `01b` | 0〜15 番を指定可 | ソフトウェア割り込み実行不可 |
| `1xb` | 設定禁止 | 設定禁止 |

ワールド遷移受付された割り込みが発生すると、ハードウェアは `IVC_TR.BWINM[7:0]` と宛先ワールドの `IVC.BWINM[7:0]`（`ITW=0` なら `IVC_TR` のみ、`ITW=1` は `IVC_S`、`ITW=2` は `IVC_NS`）の両方に同じベクタ番号を書き込みます。`TRRTE` 命令を実行しても `BWINM[7:0]` はクリアされません。ワールド遷移受付された NMI では `WID.BITW` のみ更新され、`BWINM[7:0]` は更新されません。

### 5.3 PSW（CR0）と BPSW（CR8 / 3 実体）

出典: `RXv3e SM` §1.3.2.5、§1.3.2.7

`BPSW` は `PSW` と同じビット配置を持ちます（リセット後は不定）。

```text
b31 ─ b29  b28 ─────────── b24  b23 ─ b21  b20  b19 b18  b17  b16
+--------+---------------------+---------+----+--------+----+----+
| — (0)  |      IPL[4:0]       |  — (0)  | PM | — (0)  | U  | I  |
+--------+---------------------+---------+----+--------+----+----+
  0 0 0     0  0  0  0  0        0 0 0     0    0  0     0    0   ← リセット後の値 (PSW)

b15 ─────────────────────────────────────────── b4  b3  b2  b1  b0
+--------------------------------------------------+---+---+---+---+
|                     — (予約:0)                    | O | S | Z | C |
+--------------------------------------------------+---+---+---+---+
  0  0  0  0  0  0  0  0  0  0  0  0                0   0   0   0  ← リセット後の値 (PSW)
```

| ビット | シンボル | ビット名 | R/W | Protect Zone に関係する挙動 |
|---|---|---|---|---|
| b31–b29 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b28–b24 | `IPL[4:0]` | プロセッサ割り込み優先レベル | R/W | Root / Secure は 0〜31（`00h`〜`1Fh`）。Non-secure は 0〜15（`00h`〜`0Fh`）。NS では b28（`IPL[4]`）が常に `0` にマスクされる |
| b23–b21 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b20 | `PM` | プロセッサモード設定ビット | R/W | `0`: スーパバイザ / `1`: ユーザ。例外受付で `0`。`MVTC`/`POPC` による書き換えは無効（`RTE`/`TRRTE`/`RTFI` で移行。`RXv3e SM` §1.5.4 は `TRMVTC` も併記するが、`PSW` は `TRMVTC` の対象外） |
| b19–b18 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b17 | `U` | スタックポインタ指定ビット | R/W | `0`: `ISP` / `1`: `USP`。例外受付で `0`、ユーザモード移行で `1` |
| b16 | `I` | 割り込み許可ビット | R/W | `0`: 原則禁止（NS かつ `IVC_TR.NSIC=1` 時のみ `IPR >= 16` を許可）/ `1`: 許可。例外受付で `0` |
| b15–b4 | — | 予約 | R/W | リード時 `0`、ライト時は `0` |
| b3–b0 | `O`/`S`/`Z`/`C` | 演算フラグ | R/W | オーバフロー、サイン、ゼロ、キャリー |

`IPL[4:0]` の値域とワールドの関係は次のとおりです。

```text
IPL[4:0] :  0 ────────────────── 15 | 16 ────────────────── 31
b28(IPL4):  0                    0  |  1                    1
Non-sec  :  [    使用可能 (0〜15)  ] |  × 使用不可 (0にマスク)
Secure   :  [          使用可能 (0〜31)                      ]
Root     :  [          使用可能 (0〜31)                      ]
```

Non-secure ワールドへ戻る・書き込むときに `PSW.IPL[4]`（b28）が `0` にマスクされる条件は次の 3 種類あります（あわせて `BPSW_NS.b28` も書き込み値に関わらず `0` になります）。

- Non-secure で `MVTC`、`POPC`、`MVTIPL` を実行したとき
- Non-secure で `RTE`、`RTFI` を実行したとき
- Root で `WID.BWID == 2` の状態で `TRRTE` を実行したとき（`PSW = 0EFFF_FFFFh & tmp1`）

### 5.4 WPRI（ワールド共通プロセッサ割り込み優先レベル / CR14）

出典: `RXv3e SM` §1.3.2.15（注: `RXv3e SM` p.35 本文の `PWS.IPL[4:0]` は `PSW.IPL[4:0]` の誤記です）

```text
b31 ─ b29  b28 ─────────── b24  b23 ───────────────────────────── b16
+--------+---------------------+------------------------------------+
| — (0)  |      WIPL[4:0]      |              — (予約:0)             |
+--------+---------------------+------------------------------------+
  0 0 0     0  0  0  0  0        0  0  0  0  0  0  0  0              ← リセット後の値

b15 ──────────────────────────────────────────────────────────── b0
+-------------------------------------------------------------------+
|                             — (予約:0)                             |
+-------------------------------------------------------------------+
  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0                     ← リセット後の値
```

| ビット | シンボル | ビット名 | R/W | 機能 |
|---|---|---|---|---|
| b31–b29 | — | 予約 | R（注） | リード時 `0`、ライト時は `0` |
| b28–b24 | `WIPL[4:0]` | ワールド共通プロセッサ割り込み優先レベル | R/W | 0〜31。`PSW.IPL` とは別に、全ワールド共通のマスク下限を設定する |
| b23–b0 | — | 予約 | R | リード時 `0`、ライト時は `0` |

注: `RXv3e SM` §1.3.2.15（p.34）では `b31–b29` は `R` 表記ですが、`RX74M UM` §2.2.2.14（p.253）では `R/W` 表記です（機能説明はいずれも「読むと `0`、書く場合は `0`」）。

`WPRI` は Secure と Root でのみ読み書きでき（ライトはスーパバイザモードのみ）、Non-secure からはアクセスできません。

### 5.5 割り込み受付条件（PSW.I / PSW.IPL / WPRI.WIPL / IVC_TR.NSIC の組み合わせ）

出典: `RXv3e SM` §1.3.2.5 表 1.2、§5.1.9 表 5.1

```mermaid
flowchart TD
    IN(["マスク可能割込到来 (IPR, ITW)"]) --> CI{"PSW.I == 1 ?"}
    CI -->|"No (I=0)"| CNS{"現在 NS かつ IVC_TR.NSIC == 1 ?"}
    CNS -->|"No"| REJ["受付不可"]
    CNS -->|"Yes"| CIPR16{"IPR が 16 以上 かつ WIPL より大 ?"}
    CIPR16 -->|"No"| REJ
    CIPR16 -->|"Yes"| ACC["受付可"]

    CI -->|"Yes (I=1)"| CRT{"現在ワールド == Root ?"}
    CRT -->|"Yes"| CITW{"ITW == Root ?"}
    CITW -->|"No"| REJ
    CITW -->|"Yes"| CLVL{"IPR が PSW.IPL・WIPL より大 ?"}
    CRT -->|"No (S / NS)"| CLVL
    CLVL -->|"No"| REJ
    CLVL -->|"Yes"| ACC

    ACC --> CSAME{"ITW == 現在ワールド ?"}
    CSAME -->|"Yes"| NORM["通常受付 (INTB + vec*4 / 高速は FINTV)"]
    CSAME -->|"No"| WTR["ワールド遷移受付 (Root経由 / WINTB + ITW*4)"]

    classDef ok fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef no fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef wt fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class ACC,NORM ok
    class REJ no
    class WTR wt
```

| 実行中のワールド | `PSW.I` | `IVC_TR.NSIC` | 受け付ける割り込み要求の条件 |
|---|:---:|:---:|---|
| Root | `0` | — | 受け付けない |
| Root | `1` | — | `ITW == Root` かつ `PSW.IPL < IPR` かつ `WPRI.WIPL < IPR` |
| Secure | `0` | — | 受け付けない |
| Secure | `1` | — | `PSW.IPL < IPR` かつ `WPRI.WIPL < IPR` |
| Non-secure | `0` | `0` | 受け付けない |
| Non-secure | `0` | `1` | `15 < IPR`（16 以上）かつ `WPRI.WIPL < IPR` |
| Non-secure | `1` | `0` / `1` | `PSW.IPL < IPR` かつ `WPRI.WIPL < IPR` |

記号の意味: `IPR` は割り込み要求の優先レベル、`ITW` は割り込み要求の宛先ワールド ID です。

Root 実行中は `ITW == Root` の条件が付くため、Secure や Non-secure 宛の割り込みは受け付けません。ノンマスカブル割り込み（NMI）は実行中のワールドによらず受け付け、宛先ワールドが現在と異なる場合は Root へ遷移します（遷移時の `PSW.IPL` は `1Fh`、NS 通常受付時は `0Fh`）。

### 5.6 ベクタテーブル先頭レジスタとポインタ群

出典: `RXv3e SM` §1.3.2.2〜4、§1.3.2.6、§1.3.2.8、§1.3.2.10、§1.3.2.13〜14、§1.8

| レジスタ | 32bit 全域の意味 | サイズ | 配置先オフセット・備考 |
|---|---|---:|---|
| `TRCTB` | ルートコールベクタテーブル先頭番地 | 1,024 B | `TRCTB + imm8 * 4`（`imm8` = 0〜255、`TRCALL` 用）。初期値 `8000_0000h` |
| `WINTB` | ワールド遷移割り込みベクタテーブル先頭番地 | 12 B | `WINTB + ITW * 4`（`00h`: Root、`04h`: Secure、`08h`: Non-secure）。初期値 `8000_0000h` |
| `EXTB` | 例外ベクタテーブル先頭番地（3 実体） | 124 B | 下図参照。初期値 `_TR`/`_S`: `FFFF_FF80h`、`_NS`: `7FFF_FF80h` |
| `INTB` | 割り込みベクタテーブル先頭番地（3 実体） | 1,024 B | `INTB + vec * 4`（`vec` = 0〜255、`INT`/`BRK`/割込用）。初期値 不定 |
| `ISP` | 割り込みスタックポインタ（3 実体） | — | `PSW.U=0` 時の SP。初期値 `0000_0000h` |
| `USP` | ユーザスタックポインタ（共有 1 実体） | — | `PSW.U=1` 時の SP。初期値 `0000_0000h` |
| `BPC` | 高速割り込み用バックアップ PC（3 実体） | — | 高速割り込み発生時の `PC` 退避先。初期値 不定 |
| `FINTV` | 高速割り込み分岐先番地（Root のみアクセス可） | — | Flat-Project 専用。初期値 不定 |

```mermaid
flowchart LR
    %% 例外・割込・トラップ別のベクタ参照先
    E1["リセット"] --> V1["FFFF_FFFCh (固定)"]
    E2["TRCALL #src"] --> V2["TRCTB + src*4 (1,024B / Root専用)"]
    E3["ワールド遷移割込"] --> V3["WINTB + ITW*4 (12B / Root専用)"]
    E4["セキュア例外 / 遷移NMI"] --> V4["EXTB_TR + 08h or 18h (Root専用)"]
    E5["通常例外 / 通常NMI"] --> V5["EXTB + 50h〜78h (124B / 各ワールド)"]
    E6["通常割込 / INT / BRK"] --> V6["INTB + vec*4 (1,024B / 各ワールド)"]
    E7["高速割込 (Flat専用)"] --> V7["FINTV (Root専用)"]

    classDef rt fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef wd fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    class V2,V3,V4,V7 rt
    class V5,V6 wd
```

```text
■ EXTB（例外ベクタテーブル: 124 B）
  EXTB + 00h : (予約)
  EXTB + 04h : (予約)
  EXTB + 08h : セキュア例外              ← EXTB_TR のみ使用
  EXTB + 18h : ワールド遷移受付 NMI      ← EXTB_TR のみ使用
  EXTB + 50h : 特権命令例外
  EXTB + 54h : アクセス例外
  EXTB + 5Ch : 未定義命令例外
  EXTB + 60h : アドレス例外
  EXTB + 64h : 単精度浮動小数点例外
  EXTB + 78h : 通常受付 NMI
  (固定) FFFF_FFFCh : リセットベクタ（EXTB 値に無関係）

■ WINTB（ワールド遷移割り込みベクタテーブル: 12 B）
  WINTB + 00h : 宛先ワールド 0 (Root)
  WINTB + 04h : 宛先ワールド 1 (Secure)
  WINTB + 08h : 宛先ワールド 2 (Non-secure)

■ TRCTB（ルートコールベクタテーブル: 1,024 B）
  TRCTB + 000h : TRCALL #0
  TRCTB + 004h : TRCALL #1
    ...
  TRCTB + 3FCh : TRCALL #255
```

`RXv3e SM` p.45 図 1.10 では各エントリの矢印が 4 バイト領域の下端境界（`+0Ch`、`+1Ch` 等）に付いているため、本文（§5.5）の先頭オフセット表記（`+08h`、`+18h` 等）と 4 バイトずれて見える点に注意してください。実アドレスは上図および §5.5 の値です。

## 6. Protect Zone 命令とレジスタ更新動作

出典: `RXv3e SM` §3 `TRCALL` / `TRMVFC` / `TRMVTC` / `TRRTE`（p.266〜269）、§5.2.2

```mermaid
sequenceDiagram
    participant SRC as 遷移元 (NS または S)
    participant HW as CPU ハードウェア
    participant RT as Root Monitor (SW)
    participant DST as 遷移先 (Root / S / NS)

    alt TRCALL #src 実行
        SRC->>HW: TRCALL #src
        Note over HW: WID.BWI=PSW.I / WID.BWID=WID.WID / WID.WID=00b
        Note over HW: 遷移前 PSW, PC+4 を ISP_TR へ push / PM=U=I=0
        HW->>RT: PC = *(TRCTB + src*4)
    else ワールド遷移割込（高速割込・NMI 除く）
        SRC->>HW: 割込要求 (ITW != 現在ワールド)
        Note over HW: WID.BWID=WID.WID / WID.WID=00b / WID.BITW=ITW
        Note over HW: IVC_TR と宛先 IVC の BWINM へベクタ番号設定（ITW=0 は IVC_TR のみ）
        Note over HW: 遷移前 PSW, 次または中断 PC を ISP_TR へ push
        Note over HW: PM=U=I=0 / PSW.IPL=IPR
        HW->>RT: PC = *(WINTB + ITW*4)
    end

    RT->>RT: 共有レジスタ退避・クリア
    RT->>RT: TRMVFC / TRMVTC (WID.BWID が対象ワールドを選択)
    RT->>RT: ISP_TR へ遷移先 PSW, PC を積載・WID.BWID 設定
    RT->>HW: TRRTE

    Note over HW: SP_TR から PC, PSW を pop
    opt WID.BWID == 2 (Non-secure 復帰)
        Note over HW: PSW &= 0EFFF_FFFFh (IPL[4] を 0 にマスク)
    end
    opt 復帰先 PSW.PM == 1 (ユーザモード移行)
        Note over HW: PSW.U = 1
    end
    Note over HW: WID.WID=BWID / BWID=BITW=BWI=0 / LI=0 (BWINM保持)
    HW->>DST: 遷移先を実行
```

| 命令 | コード長 | 実行権限 | ワールド外／ユーザ時 | 主なレジスタ操作 |
|---|---:|---|---|---|
| `TRCALL #imm:8` | 4 B | 全ワールド SV | ユーザ: 特権命令例外 | `WID.BWI = PSW.I`、`WID.BWID = WID.WID`、`WID.WID = 0`、`ISP_TR` へ遷移前 `PSW` と `PC+4` を push、`I=U=PM=0`、`PC = *(TRCTB + src*4)` |
| `TRRTE` | 2 B | Root SV のみ | Root 以外: 未定義命令例外<br>Root ユーザ: 特権命令例外 | `SP_TR` から `PC` と `PSW` を pop（`BWID==2` なら `0EFFF_FFFFh` でマスク）、`PM=1` へ移行時は `U=1`、`WID.WID = BWID`、`BWID = BITW = BWI = 0`、`LI = 0`（`IVC.BWINM` は保持） |
| `TRMVFC src, Rd` | 3 B | Root SV のみ | Root 以外: 未定義命令例外<br>Root ユーザ: 特権命令例外 | `WID.BWID` が示すワールドのバンキングレジスタ（または `TRCTB`/`WINTB`）から `Rd` へ転送 |
| `TRMVTC src, dest` | 3〜7 B | Root SV のみ | Root 以外: 未定義命令例外<br>Root ユーザ: 特権命令例外 | `WID.BWID` が示すワールドのバンキングレジスタ（または `TRCTB`/`WINTB`）へ転送 |

`TRMVFC` / `TRMVTC` で指定できる制御レジスタは、`ISP`、`INTB`、`BPC`、`BPSW`、`EXTB`、`IVC`、`TRCTB`、`WINTB` の 8 種類です。`WID`、`WPRI`、`FINTV`、`PSW`、`PC`、`USP`、`FPSW` は対象外なので、`MVFC` / `MVTC`（`PC` は `MVFC` のみ）を使用します。

`TRRTE` の参照先 `SP_TR` は `PSW.U==0` のとき `ISP_TR`、`PSW.U==1` のとき `USP` です（`RXv3e SM` p.269）。また `TRRTE` は汎用レジスタ・アキュムレータ・倍精度 FPU レジスタを自動で退避・クリアしないため、情報漏えいを防ぐには Root ワールドのソフトウェアが退避・クリアを行う必要があります。

## 7. 例外事象のワールド遷移有無と優先順位

出典: `RXv3e SM` §5.1、§5.2 表 5.2、§5.3 表 5.4〜5.5、§5.5、§5.6 表 5.6、§5.7 表 5.7

| 優先順位 | 例外事象 | ワールド遷移 | 参照テーブル・レジスタ | `PC`/`PSW` 退避先 | 復帰命令 |
|---:|---|:---:|---|---|---|
| 1 | リセット | 常に Root | `FFFF_FFFCh` | なし | 復帰不可 |
| 2 | NMI（通常受付） | なし | `EXTB + 78h` | 実行中ワールドの `ISP` | `RTE`（非推奨／非 Flat 不可） |
| 2 | NMI（ワールド遷移受付） | Root へ | `EXTB_TR + 18h` | `ISP_TR` | `TRRTE`（非推奨／非 Flat 不可） |
| 3 | 割り込み（通常 / 高速以外） | なし | `INTB + vec*4` | 実行中ワールドの `ISP` | `RTE` |
| 3 | 割り込み（高速） | なし | `FINTV` | Root の `BPC` / `BPSW` | `RTFI` |
| 3 | 割り込み（ワールド遷移受付） | Root へ | `WINTB + ITW*4` | `ISP_TR` | `TRRTE` |
| 4 | 命令アクセス例外 | なし | `EXTB + 54h` | 実行中ワールドの `ISP` | `RTE` |
| 5 | 命令セキュア例外 | Root へ | `EXTB_TR + 08h` | `ISP_TR` | `TRRTE`（元命令へ復帰不可） |
| 6 | 未定義命令 / 特権命令例外 | なし | `EXTB + 5Ch` / `+ 50h` | 実行中ワールドの `ISP` | `RTE` |
| 7 | 無条件トラップ（`INT` / `BRK`） | なし | `INTB + vec*4` | 実行中ワールドの `ISP` | `RTE` |
| 7 | 無条件トラップ（`TRCALL`） | Root へ | `TRCTB + src*4` | `ISP_TR` | `TRRTE` |
| 8 | アドレス例外 | なし | `EXTB + 60h` | 実行中ワールドの `ISP` | `RTE` |
| 9 | オペランドアクセス例外 | なし | `EXTB + 54h` | 実行中ワールドの `ISP` | `RTE` |
| 10 | オペランドセキュア例外 | Root へ | `EXTB_TR + 08h` | `ISP_TR` | `TRRTE`（元命令へ復帰不可） |
| 11 | 単精度浮動小数点例外 | なし | `EXTB + 64h` | 実行中ワールドの `ISP` | `RTE` |

セキュア例外を検出した場合でも、検出箇所やタイミングによっては CPU がセキュア例外を発生させない場合があります（`RXv3e SM` §5.1.4）。またハードウェア前処理中にセキュア例外が発生すると `IVC_TR.EXCSE` が `1` にセットされ、`TRRTE` で元の処理へ復帰できません。

## 8. レジスタ退避バンクと倍精度 FPU の扱い

出典: `RXv3e SM` §1.10、§1.11、`RX74M UM` §2.7（p.267–268）、§2.8（p.269）

レジスタ一括退避機能（`SAVE` / `RSTR` 命令）はオプション機能で、ワールドごとに独立したバンク領域を持ちます。`RX74M` では 1 ワールドにつき 16 バンク（バンク番号 0〜15）を搭載します。

```mermaid
flowchart LR
    CMD["SAVE / RSTR 命令 (実行中ワールド自動選択)"]
    subgraph BANKS["レジスタ退避バンク（4GB空間外 / RX74M: 各 16 バンク 0〜15 / 初期値不定）"]
        direction TB
        BTR["バンク TR (Root専用)"]:::rt
        BS["バンク S (Secure専用)"]:::s
        BNS["バンク NS (Non-secure専用)"]:::ns
    end
    IN["退避対象: R1〜R15 / USP / FPSW / ACC0 / ACC1"]:::ok
    OUT["対象外: R0(SP) / 他の制御レジスタ / 倍精度FPU (DR0〜15, DPSW, DCMR, DECNT, DEPC[RO])"]:::warn

    IN <--> CMD
    CMD <--> BTR
    CMD <--> BS
    CMD <--> BNS
    OUT -.-x|"SAVE/RSTR では退避されない"| BANKS

    classDef rt fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef s fill:#d6ecfa,stroke:#0c4a6e,color:#0c4a6e
    classDef ns fill:#d9ead3,stroke:#2d5016,color:#2d5016
    classDef ok fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#ffedd5,stroke:#c2410c,color:#7c2d12
```

| レジスタ群 | ワールド分離 | `SAVE`/`RSTR` 対象 | Root 遷移時の扱い |
|---|:---:|:---:|---|
| `ISP`, `INTB`, `EXTB`, `BPC`, `BPSW`, `IVC` | HW 分離 | 対象外 | 自動切り替え（Root 退避不要） |
| `R1`〜`R15`, `USP`, `FPSW`, `ACC0`, `ACC1` | 共有 | 対象 | `SAVE` で各ワールドのバンクへ保存可。ただし別ワールドへ渡す際はクリア・退避が必要 |
| `R0`（SP） | 共有（`PSW.U` で切替） | 対象外 | `ISP` 自体はバンキング済、`USP` は共有 |
| `DR0`〜`DR15`, `DPSW`, `DCMR`, `DECNT`, `DEPC` | 共有（オプション） | 対象外 | ハードウェア分離なし。Root SW が RAM 等へ退避・クリア（ただし `DEPC` はリードオンリのため読出しのみ） |

`RX74M` は倍精度浮動小数点コプロセッサを搭載しているため、ワールド遷移時の機密保持と状態復元では `DR0`〜`DR15` および 4 本の制御レジスタ（`DPSW` / `DCMR` / `DECNT` / `DEPC`）の扱いを忘れずに設計する必要があります。

## 9. ワールド遷移確認チェックリスト

| 確認場面 | 見るべきレジスタ・ビット | 期待される確認ポイント |
|---|---|---|
| リセット直後 | `WID`、`PSW`、`TRCTB`、`WINTB`、`ISP_*`、`USP`、`IVC_TR.NSIC` | `WID=00b`、`PM=U=I=0`、`TRCTB=WINTB=8000_0000h`、`ISP_*=USP=0`、`NSIC=0` |
| `TRCALL` 直後 | `WID.BWI`、`WID.BWID`、`WID.WID`、`PSW.I`、`ISP_TR` | `BWI` に遷移前 `PSW.I`、`BWID` に遷移前 `WID`、`WID=00b`、`I=U=PM=0`、`ISP_TR` に 8B push |
| ワールド遷移割込直後 | `WID.BITW`、`WID.BWID`、`IVC_TR.BWINM`、宛先 `IVC.BWINM` | `BITW` に宛先ワールド、`IVC_TR` と宛先 `IVC` に同じベクタ番号（NMI 時は `BWINM` 非更新、`ITW=0` なら `IVC_TR` のみ） |
| `TRMVTC`/`TRMVFC` 実行前 | `WID.BWID` | 意図した対象ワールド（`0`: `_TR`、`1`: `_S`、`2`: `_NS`）になっているか |
| `TRRTE` 実行後 | `WID`、`PSW.IPL[4]`、`PSW.PM`、`PSW.U`、`IVC.BWINM` | `BWID`→`WID`、`BWID=BITW=BWI=0`、NS 復帰時は `IPL[4]=0`、`PM=1` 復帰時は `U=1`、`BWINM` は残存 |
| セキュア例外発生時 | `IVC_TR.EXCSE`、`ISP_TR` | `EXCSE=1` なら HW 前処理中セキュア例外。いずれの場合も元処理へ `TRRTE` で戻らない |
| NS 中に `PSW.I=0` で割込 | `IVC_TR.NSIC`、`WPRI.WIPL`、割込要求 `IPR` | `NSIC=1` かつ `IPR >= 16` かつ `WIPL < IPR` のときだけ受付 |

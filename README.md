# RX74M Protect Zone Simulator

RX74M（RXv3e コア）の Protect Zone Hypervisor（Root ワールド）設計向けに、ワールド遷移時の **CPU 実在レジスタ** と **RAM バックアップ／管理データ** の動きをステップ再生で可視化する単一 HTML シミュレータです（現在は `PSW.PM=0` スーパバイザモード限定）。

## 使い方

[index.html](index.html) をブラウザで開くだけです（サーバー・ビルド不要）。

- 上部のパターン選択ボタン（または `1`〜`8` キー）でシナリオ切替（基本往復・割込突き抜け＆NS復帰・多重ネスト `CB→再SSC` を含む全 8 種）
- `|<` / `< Prev` / `Next >` / `>|` / `Play`（または `Home` / `←` / `→` / `End` / `Space`）で操作
- 右側の「処理フロー」パネル（狭い画面では下部表示）の各ステップをクリックすると任意ステップへ直接ジャンプ
- 共通・単一実体 CPU レジスタ欄に「★現役 `R0` (SP) セレクタ」（`WID × PSW.U` による接続先スタックと `USP` 退避深さ）および「制御」バー（`TRRTE` の `SP_TR` 切替・`TRCALL`・`SETPSW U` / `CLRPSW U`・`MVTC` / `TRMVTC`・`SP操作`・MMIO 書込）を表示
- 共有レジスタ表で `★ USP (U=1 SP)` を含む全共有レジスタの深さ別退避（`NS_CTX[#depth]` / `S_CTX[#depth]`）を表示し、下段の **全 5 スタック俯瞰パネル**（HW 3 実体分離で退避不要の `ISP_TR` / `ISP_S` / `ISP_NS` と、共有 1 実体のため深さ別退避・切替を行う `USP_S` / `USP_NS`）で各スタックの積載バイト数・中身（`HW退避` / `SW遷移先` / `ISP_TR ⇄ USP_S` 引越）・ポインタ退避先を強調表示
- 下部の「ジャンプ解決・アドレス変換」見出しをクリックすると非共有2段テーブル参照パネルを開閉可能

## 収録資料

- [docs/rxv3e_protect_zone_registers.md](docs/rxv3e_protect_zone_registers.md) — RXv3e コアの Protect Zone 関連レジスタ・ビット仕様・図表まとめ
- マニュアル変換 Markdown およびローカル作業用メモ（`docs/*` のうち上記以外）は再配布防止のため Git 管理外（`.gitignore` 対象）にしています。

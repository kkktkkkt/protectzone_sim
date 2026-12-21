# RX74M Protect Zone Simulator

RX74M（RXv3e コア）の Protect Zone Hypervisor（Root ワールド）設計向けに、ワールド遷移時の **CPU 実在レジスタ** と **RAM バックアップ／管理データ** の動きをステップ再生で可視化する単一 HTML シミュレータです（現在は `PSW.PM=0` スーパバイザモード限定）。

## 使い方

[index.html](index.html) をブラウザで開くだけです（サーバー・ビルド不要）。

- 上部のパターン選択ボタン（または `1`〜`7` キー）でシナリオ切替
- `|<` / `< Prev` / `Next >` / `>|` / `Play`（または `Home` / `←` / `→` / `End` / `Space`）で操作
- 右側の「処理フロー」パネル（狭い画面では下部表示）の各ステップをクリックすると任意ステップへ直接ジャンプ
- 各ワールドのブロック内にバンキングレジスタ 6 種・退避バンク（Root は `TRCTB` / `WINTB` も）を表示し、下部の `ISP_TR` スタックで直前の pop / SW 破棄と次の `TRRTE` 復帰元を確認可能
- 下部の「ジャンプ解決・アドレス変換」見出しをクリックすると非共有2段テーブル参照パネルを開閉可能

## 収録資料

- [docs/rxv3e_protect_zone_registers.md](docs/rxv3e_protect_zone_registers.md) — RXv3e コアの Protect Zone 関連レジスタ・ビット仕様・図表まとめ
- マニュアル変換 Markdown およびローカル作業用メモ（`docs/*` のうち上記以外）は再配布防止のため Git 管理外（`.gitignore` 対象）にしています。

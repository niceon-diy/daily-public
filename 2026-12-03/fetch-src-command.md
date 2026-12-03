# ソース取得コマンド

フレームワークのルートディレクトリから実行する。

```bash
cd logical-servers/<LS_ID>  # <LS_ID> を実際のIDに置換
pwd
ls -l fetch-src.sh
bash fetch-src.sh all
```

取得前に対象リポジトリとブランチの設定を確認する。取得後に配置先を確認する。

## Step 2：取得後の配置確認

論理サーバーディレクトリで実行する。

```bash
grep -n 'localPath' .claude/logical-server.json
ls -l subsystems/{lbs,lci}/src/
```

取得先と localPath の一致を確認する。不一致の場合は次工程に進む前に解消する。

## Step 2：配置先の不一致対応

取得済みディレクトリにブランチ名の接尾辞が付く場合、Claude Code に fetch-src.sh の配置先命名処理の修正を依頼する。共通FWと localPath は変更しない。既存の取得済みディレクトリは移動先が存在しないことを確認してからリネームする。再取得は不要。

修正後の確認（論理サーバーディレクトリで実行）：

```bash
bash -n fetch-src.sh
grep -n 'named_dir=' fetch-src.sh
grep -n 'localPath' .claude/logical-server.json
ls -l subsystems/{lbs,lci}/src/
```

配置先の一致とソースの存在を確認してから次の工程へ進む。

## Step 3：参照資料の調査（AIへの依頼）

Boxの対象業務フォルダ配下にある「設計書一覧」を起点として、O3W定義資料、LBS画面詳細設計書、LCI IF設計書を調査してください。対象LSは指定されたものとし、今回はLDIを対象外とします。

一覧に記載されたリンクや格納先を確認し、資料種別、ファイル名、Box格納パス、対象バージョン、配置先ディレクトリ、取得可否を一覧化してください。複数候補がある場合は対象バージョンとの整合性を確認してください。

まずは調査のみ実施し、ダウンロード・配置はユーザー確認後に行ってください。結果のみ簡潔に報告してください。

なお、Step 2 の配置先不一致は現時点では修正せず、実際に問題が発生した場合に対応する。

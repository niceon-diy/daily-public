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

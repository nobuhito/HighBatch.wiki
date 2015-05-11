# Masterインストール

以下はUnix系へのインストールを想定しています。

```
git clone https://github.com/nobuhito/HighBatch.git
cd HighBatch
cp config.toml.sample config.toml
nano config.toml
go get ...
go build main.go
./main
```

GitHubよりHighBatchをクローンしconfig.tomlを調整し、不足しているGoのライブラリを入れてからmain.goをビルドしてバイナリを起動させるだけです。

起動させた後、http://localhost:8081/へアクセスしてHighBatchの画面が表示されたらMasterのインストールは成功です。
![install_master_1](install_master_1.png)

config.tomlの内容については以下を参考にしてください。

```
[Master]
  Host = "highbatch" # Workerから見たMasterサーバーのホスト名（今回はMasterなのでインストールしたホストの名前）
  Port = "8081"      # Workerから接続するMasterサーバーのポート （Workerからアクセスするポート）

[Worker]
  Host = "highbatch" # Workerのホスト名（MasterでTaskを実行しない場合は不要ですがMaster.Hostと同じ値にしてください）
  Port = "8081"      # Workerのポート（MasterでTaskを実行しない場合は不要ですがMaster.Hostと同じ値にしてください）
  LogLevel = 0       # 0:自動設定 1:info以上 2:alert以上 3: errorのみ
  IsMaster = true    # Masterにする場合はtrueにしてください

[notify.mailInfo] # タスクが正常終了しなかった場合のメール送信が不要でしたらこの項目は追加する必要ありません
  fromAddress = "from@example.com" # メール送信元
  toAddress = ["to@example.com"]   # メール送信先
  host = "example.com"             # SMTPホスト
  port = "25"                      # SMTPポート
```




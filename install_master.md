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
![install_master_1](/nobuhito/HighBatch/blob/master/doc/install_master_1.png)

config.tomlの内容については以下を参考にしてください。

```
[Master]
  # Workerから見たMasterサーバーのホスト名（今回はMasterなのでインストールしたホストの名前）
  Host = "highbatch"
  # Workerから接続するMasterサーバーのポート （Workerからアクセスするポート）
  Port = "8081"

[Worker]
  # Workerのホスト名（MasterでTaskを実行しない場合はMaster.Hostと同じ値）
  Host = "highbatch" 
  # Workerのホスト名（MasterでTaskを実行しない場合はMaster.Hostと同じ値）
  Port = "8081"
  # 0:自動設定 1:info以上 2:alert以上 3: errorのみ
  LogLevel = 0
  # Masterにする場合はtrueにしてください
  IsMaster = true

# タスクが正常終了しなかった場合のメール送信が不要でしたら
# 以下の項目は追加する必要ありません
[notify.mailInfo] 
  fromAddress = "from@example.com" # メール送信元
  toAddress = ["to@example.com"]   # メール送信先
  host = "example.com"             # SMTPホスト
  port = "25"                      # SMTPポート
```
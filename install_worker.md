# Workerインストール

以下はWindowsへのインストールを想定しています。

## 簡易的な起動

1. Windows用にビルドしたExeファイルを任意のフォルダにコピー
1. ダブルクリックして一回起動
1. config.tomlができるのでUTF8を解釈できるエディタで編集
1. ダブルクリックして再度起動

## Windowsのサービスとして起動

上記の「簡易的な起動」を実行すると出来る `command\win_service_install.bat` を管理者権限で実行すると
HighBatchサービスが登録されるので、管理者としてサービスを起動させる。

## 起動の確認

Webブラウザで `http://localhost:8081/conf` へアクセスすると設定内容がJSON形式で表示されれば起動OK  
![install_worker_1](/nobuhito/HighBatch/blob/master/doc/install_worker_1.png)

## Config.tomlについて

config.tomlの内容については以下を参考にしてください。

```toml
[Master]
  # Workerから見たMasterサーバーのホスト名
  Host = "highbatch"
  # Workerから接続するMasterサーバーのポート
  Port = "8081"

[Worker]
  # Workerのホスト名（インストールしたWorkerのホスト名）
  Host = "highbatch" 
  # Workerのホスト名（インストールしたWorkerのポート）
  Port = "8081"
  # 0:自動設定 1:info以上 2:alert以上 3: errorのみ
  LogLevel = 0
  # Masterではないのでfalseのままいじらない
  IsMaster = false
```


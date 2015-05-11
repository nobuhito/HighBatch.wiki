MasterとWorkerのインストールが無事に完了すると、Workerが定期的にMasterと通信を初めます。

通信状態は `http://highbatch:8081/worker/list` へアクセスすることで確認出来ます。  
![check_config_1](/nobuhito/HighBatch/blob/master/doc/check_config_1.png)

もし設定したWorkerが登録されていない場合は、Workerの `config.toml` を見なおしてみてください。
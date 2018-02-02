# 掘る奴

## 構築

自動で起動します

```
wget -q https://raw.githubusercontent.com/dolpen/setup_zny_miner/dolpen/setup_rig.sh -O - | sudo POOL_STARTUM=<stratum+tcp://your.startum:port> POOL_USER=dolpen WORKER_NAME=hoge WORKER_PASSWORD=piyo sh
```

## cpuminer の変更 

再起動がかかります

```
wget -q https://raw.githubusercontent.com/dolpen/setup_zny_miner/develop/migrate_drill.sh -O - | sudo REPOS=<git clone url> sh
```

## プールやプールユーザー情報の変更

再起動がかかります

```
wget -q https://raw.githubusercontent.com/dolpen/setup_zny_miner/develop/migrate_invoker.sh -O - | sudo POOL_STARTUM=<stratum+tcp://new.startum:port> POOL_USER=dolpen WORKER_NAME=hoge WORKER_PASSWORD=piyo sh
```

## CPUとスレッド数

* `core id == 0` の論理コアのみ使います (HT/SMTを使わない設定を意図しています)
* 論理コアに `core id == 0` のものしかない場合は1つ使用コアを減らします
* 従って、論理コアのどれかはフリーになるよう保護されます
* デフォルトで使用されている cpuminer の CPU アフィティ設定オプションもこれに準じます

## やる気の注入

My ZNY address : `ZwP7RftN9WWfi5f99mLY9gnW1xdcCvE8mZ`

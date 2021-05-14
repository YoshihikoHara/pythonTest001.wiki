Ubuntu 20.04 LTS に kubernetesを構築(docker.io)
https://qiita.com/nnagashima/items/d7deb00d086b6e276eea

Kubernetes Operator とは
https://www.redhat.com/ja/topics/containers/what-is-a-kubernetes-operator

Zalando ~ installation ~
https://ryo-xjsbx.hatenablog.com/entry/zalando-postgres

Zalando Postgres Operatorの紹介
https://www.sraoss.co.jp/tech-blog/pgsql/zalando-postgres-operator/

Zalando Postgres Operator を試してみた
https://nnstt1.hatenablog.com/entry/2021/01/22/070000#Web-UI

2.3.5 サービスまたはデプロイメントの削除
https://docs.oracle.com/cd/F33069_01/orchestration/kubectl-delete.html

2019年版・Kubernetesクラスタ構築入門
マスターノードで「kubeadm token create --print-join-command」コマンドを実行するとトークンが再生成されて表示される。
https://knowledge.sakura.ad.jp/20955/

コンテナ初心者がKubernetesによるNFSボリュームマウントができるようになるまで
https://qiita.com/kurage0807/items/6905d899b025dd2353f3

k8s永続化ボリューム StorageClass, PersistentVolume, PersistentVolumeClaimまとめ
https://qiita.com/murata-tomohide/items/ed98374ff19d8b0d9c57

Kubernetesでローカルストレージを有効活用しよう
https://blog.cybozu.io/entry/2019/11/08/090000


Kubernetes のデータ永続化が複雑でよくわからないから調べた
https://qiita.com/aki_55p/items/c802a647c59eda43ce4d


Cluster manifest reference
「Volume properties」
https://github.com/zalando/postgres-operator/blob/master/docs/reference/cluster_manifest.md

Storage Classes
https://kubernetes.io/docs/concepts/storage/storage-classes/

Pgpool-II 4.2.2 文書
8.5. Kubernetesの設定例
https://www.pgpool.net/docs/latest/ja/html/example-kubernetes.html

PostgreSQLのマスタ判断
http://tyawan080.hatenablog.com/entry/2014/05/12/234226
※ psql -h localhost  -c  "SELECT pg_is_in_recovery();"の結果が f か t か
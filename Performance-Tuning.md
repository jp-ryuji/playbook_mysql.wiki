- [MySQLパフォーマンスチューニングTIPS](https://speakerdeck.com/yoshiakiyamasaki/mysqlpahuomansutiyuningutips)

- [なぜ、SQLは重たくなるのか？](https://employment.en-japan.com/engineerhub/entry/2017/06/26/110000)
  - ネステッドループ結合（Nested Loop Join）
    - MySQLはテーブル結合にこのアルゴリズムしか使えません。
    - MySQLは、「複雑なアルゴリズムはなるべくサポートしない」という設計思想に基づいて作られているからです。その代わりに、「よく使われる機能を高速にすること」を重視しています。
    - テーブル結合を使わないシンプルなSQL文の実行速度は、PostgreSQL よりもMySQLの方が上。
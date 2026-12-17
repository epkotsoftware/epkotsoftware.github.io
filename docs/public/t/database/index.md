# データベース編

## データベース入門

- 動画（データベース入門）
  - `2:29` 13_データベースとは
    - <https://www.youtube.com/watch?v=aJbJnjp7BAU>
  - `3:05` 06_SELECT文とは
    - <https://www.youtube.com/watch?v=nQi7dqaN3k0>
  - `1:36` 05_INSERT文とは
    - <https://www.youtube.com/watch?v=jwk5zBHorAE>
  - `1:34` 04_UPDATE文とは
    - <https://www.youtube.com/watch?v=pros1w9ralc>
  - `2:16` 03_DELETE文とTRUNCATE文とは
    - <https://www.youtube.com/watch?v=8QO3LhaIZmc>
  - `2:11` 08_トランザクション管理とは
    - <https://www.youtube.com/watch?v=wZij2RrSqc4>
- 記事
  - データベースの基礎知識【実例を交えて説明】 <https://blog.senseshare.jp/whats-database.html>
  - データベース操作の基礎を学ぼう！SELECT編 <https://blog.senseshare.jp/select.html>
  - データベース操作の基礎を学ぼう！INSERT編 <https://blog.senseshare.jp/insert.html>
  - データベース操作の基礎を学ぼう！UPDATE編 <https://blog.senseshare.jp/update.html>
  - データベース操作の基礎を学ぼう！DELETE編 <https://blog.senseshare.jp/delete.html>
  - トランザクション管理とは？ <https://blog.senseshare.jp/database-transaction.html>
- 動画（参考：設計・セキュリティ）
  - `3:18` 01_データベース設計のやり方
    - <https://www.youtube.com/watch?v=9hrFjp4wqc0>
  - `3:23` 07_正規化とは
    - <https://www.youtube.com/watch?v=11ZwCaJWWyw>
  - `3:35` 02_SQLインジェクション
    - <https://www.youtube.com/watch?v=crigrYVV3D0>
- 動画（参考：PHPからデータベースを操作する）
  - `3:02` 12_PHPからデータベースを操作する手順
    - <https://www.youtube.com/watch?v=Nqy6j0VOw0E>
  - `3:02` 11_プレースホルダとは
    - <https://www.youtube.com/watch?v=5CtvaTOufaQ>
  - `1:56` 10_queryとprepareの使い分け
    - <https://www.youtube.com/watch?v=A8UARgSvv0s>
  - `1:59` 09_フェッチモードとは
    - <https://www.youtube.com/watch?v=pVWEbdMRdBw>

### 論理削除

- `論理削除（ソフトデリート）とは - 意味をわかりやすく - IT用語辞典 e-Words`
  - <https://e-words.jp/w/論理削除.html>

| 特徴 | 物理削除 | 論理削除 |
| --- | --- | --- |
| レコード削除 | SQLのDELETE文で削除<br>データが永久に削除される | SQLのUPDATE文で削除<br>削除扱いになり、レコードは保持される |
| レコード復元 | 不可 | SQLのUPDATE文で復元可 |
| 関連レコード | 関連レコードも削除 | 関連レコードは保持される |
| データベースのサイズ | 削除されたデータの領域が解放される | 削除されたデータの領域は解放されない<br>論理削除用のカラムのサイズが追加される。 |
| パフォーマンス | インデックス再計算による影響あり | インデックス再計算の影響が少ない可能性あり|

以下は、論理削除カラムの例です。

| カラム名の例 | データ型 | 解説 | 使用方法 |
| --- | :---: | --- | --- |
| `deleted_at` | TIMESTAMP<br>or<br>DATETIME | Laravel等のフレームワークで利用され<br>削除日時がわかるメリットがあります。 | 未削除: `null`<br>削除: 削除日時 |
| `is_deleted`<br>`is_delete`<br>`delete_flag`<br>`delete_flg` | TINYINT<br>or<br>BOOLEAN<br>or<br>BIT | 削除日時が不要な場合に利用され<br>容量が少なくて済むのがメリットです。<br>レコード数の多いプロジェクトや、古いプロジェクトで利用されることが多いです。 | 未削除: `0`<br>削除: `0`以外（基本は`1`） |

以下はMySQLのCREATE TABLEの例です。  

```sql
CREATE TABLE `<テーブル名>` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `is_deleted` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`)
)
```

```sql
CREATE TABLE `<テーブル名>` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `deleted_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
);
```

- `Laravel 10.x Eloquentの準備 ソフトデリート`
  - <https://readouble.com/laravel/10.x/ja/eloquent.html#soft-deleting>

## SQL入門

- 基本情報技術者試験で覚えておきたいSQL文の基本構文について
  - <https://www.foresight.jp/fe/column/sql/>
- 動画
  - `4:15` 14_SQL講座① SELECTの基本
    - <https://www.youtube.com/watch?v=N9HRpvD-V_Q>
  - `3:35` 15_SQL講座② GROUP BYと集計関数
    - <https://www.youtube.com/watch?v=x2evlevvg5M>
  - `3:52` 16_SQL講座③ テーブルの結合
    - <https://www.youtube.com/watch?v=5Q0jziBQvvM>
  - `3:15` 17_SQL講座④ CASE式
    - <https://www.youtube.com/watch?v=Qk3Z5xTMh9w>
  - `3:32` 18_SQL講座⑤ サブクエリ
    - <https://www.youtube.com/watch?v=M_mWJxmlXXo>
  - `2:49` 19_IT用語「SQL」
    - <https://www.youtube.com/watch?v=rSzm-eGjvnc>
  - `19:26` 20_MySQL入門 データベースとSQLの基本
    - <https://www.youtube.com/watch?v=_kHlJEPqMyE>

## SQLコマンド実行順

SELECTを使う際に実行される順番は、記述順ではなく  
下記の順になります。

| 順序 | コマンド | 説明 |
| :---: | :---: | --- |
| 1 | FROM | どのテーブルからデータを取得するかを指定する |
| 2 | JOIN | 複数のテーブルを結合する |
| 3 | WHERE | 取得するデータを条件に基づいて絞り込む |
| 4 | GROUP BY | データをグループ化する |
| 5 | HAVING | グループ後のデータに対して、条件に基づいて絞り込む |
| 6 | SELECT | 取得するデータの列を指定する |
| 7 | ORDER BY | 取得データを指定した列で昇順or降順にソートする |
| 8 | LIMIT | 取得データの件数を制限する |

## Where句とHaving

初心者には違いがわからないことが多いので、しっかり理解しておきましょう。

- `【SQL】一目でわかる!HAVINGとWHEREの違いと活用方法`
  - <https://www.sejuku.net/blog/73003>

## サブクエリ

[SQL練習問題](#sql練習問題)で、サブクエリ関連でつまずいたら  
以下の資料で復習しましょう。

- `2:27` 21_SQL超入門 サブクエリで二段階の集計
  - <https://www.youtube.com/watch?v=6U0Q2IvVMAQ>
- `【SQL】スカラ・サブクエリを１分でわかりやすく解説`
  - <https://it-biz.online/it-skills/scalar-subquery/>
- `SQLでIN句を使おう!基本からサブクエリ活用方法まで一覧紹介`
  - <https://www.sejuku.net/blog/72497>
- `2:58` 22_基本情報技術者のSQL 副問合せ
  - <https://www.youtube.com/watch?v=CDAOP0MZXPI>
- `3:32` 18_SQL講座⑤ サブクエリ（動画：SQL入門でも学習済み）
  - <https://www.youtube.com/watch?v=M_mWJxmlXXo>
- 【公式】`MySQL :: MySQL 8.0 リファレンスマニュアル :: 13.2.11 サブクエリー` （難しければ飛ばしてください）
  - <https://dev.mysql.com/doc/refman/8.0/ja/subqueries.html>

## SQL練習問題

- SQL練習問題 – 一覧まとめ
  - <https://tech.pjin.jp/blog/2016/12/05/sql練習問題-一覧まとめ/>
  - 学習対象外の課題
    - Viewについては、最近は使用している現場が少ないため、`73, 74, 75`は任意学習とします。  
      「`72 Viewとは`」のみ学習しておきましょう。
      - `73 Viewの作成`
      - `74 Viewの変更・更新`
      - `75 Viewの削除`

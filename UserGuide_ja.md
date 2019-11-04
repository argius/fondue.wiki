## 概要

Fondueは、Spring Bootのサブフレームワークです。

Controller-Service-DAOの構成のうち、DAOはMyBatisGeneratorを使用して生成し(`genModel`)、MyBatisのマッピング情報を元にして、CRUDのソースコード一式（Service,Controller,Form,Thymeleaf template）を生成します(`genCrud`)。  
それ以外のリソースは、初期化(`initApp`)の時に追加されます。

ただし、データベースの管理（Flywayなど）は現時点では含まれていません。  
サンプルアプリケーションのデータベースは、手動で管理する必要があります。例は後述します。

以上を実行すると、Spring Bootアプリケーションが起動できます(`bootRun`)。

以下のサンプルアプリケーションが利用できます。
なお、これらのサンプルは、Fondueができることを示すためのものであり、Spring Boot自体については最低限の機能しか実装していません。

### fondue-app1
 * [http://localhost:8080/](http://localhost:8080/)

本リストのBooksと、チャット風アプリRemarksがあります。

`genModel`を実行する前に、H2databaseに以下のファイルに記載しているDDLでテーブルを作成してください。  
`$(fondue-root)/examples/fondue-app1/config/ddl-sql.txt`

### 自動生成アプリ
 * [http://localhost:8080/dummies/list](http://localhost:8080/dummies/list)

上記の手順を実行すると、これが作られます。

`genModel`を実行する前に、H2databaseに以下のDDLでテーブルを作成してください。  
```
-- jdbc:h2:file:~/fondue;AUTO_SERVER=TRUE
create schema app1;
create table app1.dummies (
  id            bigint not null       auto_increment           , -- ID
  created       timestamp not null    default current_timestamp, -- 作成日時
  updated       timestamp not null    default current_timestamp, -- 更新日時
  disabled      smallint not null     default 0                , -- 無効フラグ
  title         varchar(256) not null                          , -- 題名
  note          varchar(256),                                    -- 備考
  primary key(id)
);
```


## その他の情報

CRUD生成はApache Velocityを使用しているので、Velocityテンプレートを編集すれば、お好みのソースコードにカスタマイズできます。
テンプレートは以下のパスにあります。
`$(fondue-root)/framework/src/main/resources/fondue/gen`

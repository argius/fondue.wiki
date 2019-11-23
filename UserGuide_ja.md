## 概要

Fondueは、Spring Bootのサブフレームワークです。

Controller-Service-DAOの構成のうち、DAOはMyBatisGeneratorを使用して生成し(`genModel`)、MyBatisのマッピング情報を元にして、CRUDのソースコード一式（Service,Controller,Form,Thymeleaf template）を生成します(`genCrud`)。  
それ以外のリソースは、初期化(`initApp`)の時に追加されます。

バージョン1.3.0より、Flywayをサポートしました。  
`dbMigrate`を実行すると、テスト用のH2データベースが構築されます。  

以上を実行すると、Spring Bootアプリケーションが起動できます(`bootRun`)。

以下のサンプルアプリケーションが利用できます。
なお、これらのサンプルは、Fondueができることを示すためのものであり、Spring Boot自体については最低限の機能しか実装していません。

### fondue-app1
 * [http://localhost:8080/](http://localhost:8080/)

本リストのBooksと、チャット風アプリRemarksがあります。  
`genModel`を実行する前に、`dbMigrate`を実行してください。。  

### 自動生成アプリ
 * [http://localhost:8080/dummies/list](http://localhost:8080/dummies/list)

README.mdに記載されている手順(To create a new app)を実行すると、これが作られます。
`genModel`を実行する前に、`dbMigrate`を実行してください。。  


## その他の情報

CRUD生成はApache Velocityを使用しているので、Velocityテンプレートを編集すれば、お好みのソースコードにカスタマイズできます。
テンプレートは以下のパスにあります。
`$(fondue-root)/framework/src/main/resources/fondue/gen`

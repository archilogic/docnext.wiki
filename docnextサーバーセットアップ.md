h1. Docnextサーバーセットアップ

h2. tomcatをインストール

この実行ユーザー名に合わせてdocnextサーバーの設定ファイルを作成
（例：config.tomcat6.properties


h2. Mysqlをインストール

docnextサーバーの設定に合わせてDB、テーブル、ユーザーを作成
（例：DB名=docnext、ユーザー名=sa、パスワード=sa
テーブル定義
<pre>
CREATE TABLE `Document` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `json` varchar(255) DEFAULT NULL,
  `processing` bit(1) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8;
</pre>


h2. 必要なライブラリをインストール（xpdf、ImageMagick）

docnextサーバーの設定に合わせてxpdfのpdftoppmとpdfinfo、ImageMagickのidentifyを配置
（例：/usr/bin以下に配置


h2. 必要なバイナリを生成（dnconv）

docnextサーバーのプロジェクト内にあるdnconv.cをコンパイル（注：gccの環境が必要
生成されたバイナリdnconvをdocnextサーバーの設定に合わせて配置
（例：/usr/share/tomcat6/docnext/以下に配置


h2. ドキュメント保存場所を作成

docnextサーバーの設定に合わせてドキュメント保存用のフォルダを作成
（例：/usr/share/tomcat6/docnext/以下にrepositoryディレクトリを作成


h2. docentサーバーをbuildして生成されたwarファイルをtomcatに配備
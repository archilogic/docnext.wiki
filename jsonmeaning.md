# Jsonファイル（ドキュメントメタ情報）意味定義

### ドキュメント全体のメタ情報
例) http://somedomain.com/docnext/dispatch/static/2/info.json
[結果]
<pre>
<code class="json">
{"binding":0,"flow":1,"id":2,"pages":3,"publisher":"NO PUBLISHER","singlePages":[],"title":"NO TITLE","toc":[],"types":[0]}
</code>
</pre>

|binding|left, right (本の綴じ方)|
|flow|(現在未使用) left, right (遷移方向)|
|id|(現在未使用) ドキュメントID|
|pages|ページ総数|
|publisher|(現在未使用) 出版社名|
|singlePages|見開き時に単独ページとして表示したいページ番号 (0 origin)|
|title|(現在未使用) タイトル|
|toc|TOCELEMの配列|
|types|0: イメージビューに対応, 1: テキストビューに対応|
|minVersion|対象ドキュメントを表現するのに必要なビューアの最低バージョン|

TOCELEM
<pre><code class="json">
{page: 0, text:"chapter 1"}
</code></pre>

|page|開始ページ数 (0 origin)|
|text|目次名|

※ flowとbindingは大体のケースでは逆になることに注意

---

h3. イメージビューのメタ情報

例) http://somedomain.com/docnext/dispatch/static/2/image/image.json
[結果]
<pre><code class="json">
{"actualWidth":-1,"height":3508,"isUseActualSize":false,"maxLevel":2,"maxNumberOfLevel":3,"width":2479}
</code></pre>

|actualWidth|[非推奨] (現在未使用) 実際の幅|
|height|画像の高さ|
|isUseActualSize|最大レベルでの画像のサイズを{width, height}として取得/表現する (最大レベルが必ず取得されることを前提)|
|maxLevel|ズームレベルの最大値 (0 origin)|
|maxNumberOfLevel|テクスチャを最大何段階取得/表示するか|
|width|画像の幅|

※ width, height は isUseActualSize でない場合はそれらの値の比のみが使われる
※ maxNumberOfLevel は 未定義や0の場合は3(デフォルト)として扱われる

h1. Annotationのフォーマット覚書

<pre>
interface Action {
   }
//　ページ遷移
   class GoToPageAction implements Action {
       public String action = "GoToPage";
       public int page;
   }

   class PageAnnotationInfo {
       public Region region;  //アノテーションエリアのポジション
       public Action action;
   }
// URLジャンプ
   class URIAction implements Action {
       public String action = "URI";
       public String uri;
   }
</pre>
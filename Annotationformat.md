h1. Annotationのフォーマット覚書

<pre>
interface Action {
   }

   class GoToPageAction implements Action {
       public String action = "GoToPage";
       public int page;
   }

   class PageAnnotationInfo {
       public Region region;
       public Action action;
   }

   class URIAction implements Action {
       public String action = "URI";
       public String uri;
   }
</pre>
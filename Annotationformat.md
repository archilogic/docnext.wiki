# Annotationのフォーマット覚書


## 新フォーマット
<pre>
[
	{
		"action": {
			"action": "GoToPage",
			"page": 1
		},
		"region": {
			"height": 0.08080808073282242,
			"width": 0.20915032923221588,
			"x": 0.05000000074505806,
			"y": 0.038636334240436554
		}
	},
	{
		"action": {
			"action": "URI",
			"uri": "http://www.google.com/"
		},
		"region": {
			"height": 0.08080808073282242,
			"width": 0.33087581396102905,
			"x": 0.3356078267097473,
			"y": 0.45595958828926086
		}
	},
	{
		"action": {
			"action": "Movie",
			"provider": "custom",
			"target": "http://www.archilogic.jp/docnext_movie/demo0.mp4",
			"protocol": "progressive",
                        "viewType" : "frame" | "embed"
			"useDRM": false
		},
		"region": {
			"x": 0.4,
			"y": 0.2,
			"width": 0.2,
			"height": 0.116
		}
	}
]
</pre>


## 旧フォーマット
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
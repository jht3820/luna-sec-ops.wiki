
현재 LUNA SEC-OPS에서는 가장 많이 사용되는 그리드는 [Datatable](https://keenthemes.com/keen/?page=docs&section=html-components-datatable)을 사용하고 있습니다.

## Code Sample

### 1. datatable 생성

<pre>
   <code>

      $.osl.datatable.setting(targetId, config)

      @param targetId : datatable이 생설될 대상 Id
      @param config : datatable 설정값
      @return dataTableObject


      datatable의 기본 설정은 다음과 같습니다.

      var datatableObj = $.osl.datatable.setting(datatabel이 생설될 대상 Id, {
			data: {
				source: {
					read: {
						url: datatable에 세팅될 data를 조회할 url,
					}
				}
			},
			columns: [
				{field: "column key", title: "column 명", textAlign: 'center', width: 컬럼 width 길이값}
			],
			searchColumns: [
                                // 추가 검색 컬럼 지정
				{field: '검색 column key값', title:"column 명", searchOrd: 검색 목록에서 순번},
			],
			rows:{
                                // row 클릭 시 체크박스 체크 여부 - true, false
				clickCheckbox: true
			},
			actionBtn:{
                                "title": "action 버튼 title 명",
                                "width" : action 버튼영역 width 값
                                // action 사용여부를 true, false로 지정한다.
                                // 기본 action 버튼 : search, insert, update, delete, click, dblClick
			},
			actionTooltip:{
				// 사용하는 action 버튼의 tooltip 지정
                                // 예) "insert":"신규 프로젝트 등록"
			},
			actionFn:{
                                // action 버튼 클릭 시 호출될 함수 지정
                                // 사용자 정의 함수도 별도로 지정한다.
				"insert":function(datatableId, type, rowNum, elem){
						
				},
				"update":function(rowData, datatableId, type, rowNum, elem){
					
				},
				"delete":function(rowDatas, datatableId, type, rowNum, elem){
					
				},
                               "click":function(rowData, datatableId, type, rowNum, elem){
						
				},
				"dblClick":function(rowData, datatableId, type, rowNum, elem){
						
				}
			},
			theme: {
				 actionBtnIcon:{
					// action 버튼의 아이콘 지정
				 }
			 },
                         callback:{
                                 // datatable init 완료 후 callback
				 initComplete : function(evt, config){
					
				 },
                                 // ajax 완료 후 callback
				 ajaxDone: function(evt, list){
                                  
                                 }
                          }
		});

   </code>
</pre>

### 2. datatable 검색 영역 지정

```
<div class="row">
 <div class="col-lg-3 col-md-6 col-sm-12">
    <div class="osl-datatable-search" data-datatable-id="datatable ID 지정"></div>
 </div>
</div>
<div class="kt_datatable" id="datatable ID 입력"></div>


검색 영역이 생성될 div에 data-datatable-id="datatable ID"를 지정합니다.
datatable 설정에서 search:true로 된 colunm이 자동적으로 세팅됩니다.
```


### 3. datatable 외부 버튼과 datatable의 action function 연결

datatable 외부에 있는 버튼 클릭 시 datatable의 특정 action function을 동작하게 하려면 다음과 같이 설정합니다.

```
<button type="button" class="btn btn-outline-brand" data-datatable-id="datatable ID 지정" data-datatable-action="action function 명 지정"  tabindex="1">
     <i class="fa fa-trash-alt"></i>삭제
</button>


버튼에도 data-datatable-id="datatable ID"를 지정합니다. 그리고 버튼 클릭 시 동작할 function을 data-datatable-action에 입력합니다.
예를 들어 insert라는 action function을 동작하게 하려면 data-datatable-action="insert"를 입력합니다,
```


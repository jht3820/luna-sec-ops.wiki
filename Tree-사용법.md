
현재 LUNA SEC-OPS에서는 오픈소스인 [jstree](https://www.jstree.com/)를 사용하고 있습니다.

## Code Sample

$.osl.tree.setting()를 사용하여 tree를 생성합니다.

<pre>
<code>
   $.osl.tree.setting(targetId , config)
 
   @param targetId : tree가 생성될 대상 id
   @param config : tree 설정값
   @return treeObject

   <tree 사용 샘플>

   var treeObj = $.osl.tree.setting(tree가 생성된 대상 ID, {
			data:{
				url: tree에 세팅된 data를 조회할 url,
				key: tree key 값,
				pKey: 부모 key값,
				labelKey: tree에 표시될 label의 key값,
				type: tree type
			},
			types : {
                          tree type에 지정한 값에 따라 types에 설정
                        },
			search:{
				//대소문자 구분
				case_insensitive : true,
				//검색 결과 노드만 표시
				show_only_matches: true,
				//show_only_matches: true 일때 하위 노드도 같이 표시 할건지
				show_only_matches_children: true,
			},
                        // actionFn에는 tree의 각 action에 따라 실행될 함수를 설정한다.
			actionFn:{
                                // 등록
				"insert":function(treeObj, nodeData){
					
				},
                                // 수정
				"update": function(treeObj, nodeData){
					
				},
                                // 삭제
				"delete": function(treeObj, nodeData){
					
				}
			},
                        // tree의 callback 설정
			callback:{
                                // tree node 클릭 시
				onclick: function(treeObj,selNode){
					
				},
                                // tree init
				init: function(treeObj,data){

				}
			}
		});

     
      tree에서 지정한 action function과 연결된 buttion을 설정한다.

</code>
</pre>

    <button type="button" class="btn osl-tree-action" data-tree-id="tree 대상ID" data-tree-action="tree action function" >
          <i class="fa fa-list"></i>조회
    </button>
 
       data-tree-id에는 tree가 생성되는 대상 ID를 입력한다.
       data-tree-action에는 현재 버튼을 클릭 시 tree에서 어떤 action function을 호출할지를 입력한다.
       예를들어 등록이면 data-tree-action="insert"를 입력한다.



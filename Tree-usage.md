
Currently, LUNA SEC-OPS is using the open source [jstree](https://www.jstree.com/).

## Code Sample

Create a tree using $.osl.tree.setting().

<pre>
<code>
   $.osl.tree.setting(targetId , config)
 
   @param targetId : Target id where tree will be created
   @param config : tree setting value
   @return treeObject

   <tree usage sample>

   var treeObj = $.osl.tree.setting(Target ID where tree was created, {
			data:{
				url: The url to search the data set in the tree,
				key: tree key value,
				pKey: parent key value,
				labelKey: tree label key value,
				type: tree type
			},
			types : {
                          Set in types according to the value specified in tree type
                        },
			search:{
				// Case sensitive
				case_insensitive : true,
				// Show search results nodes only
				show_only_matches: true,
				//show_only_matches: When true, whether to display sub-nodes as well
				show_only_matches_children: true,
			},
                        // In actionFn, set the function to be executed according to each action of the tree.
			actionFn:{
                                // Insert Action
				"insert":function(treeObj, nodeData){
					
				},
                                // Update Action
				"update": function(treeObj, nodeData){
					
				},
                                // Delete Action
				"delete": function(treeObj, nodeData){
					
				}
			},
                        // tree callback setting
			callback:{
                                // When you click the tree node
				onclick: function(treeObj,selNode){
					
				},
                                // tree init
				init: function(treeObj,data){

				}
			}
		});

</code>
</pre>


```
Next, set the buttion connected to the action function specified in the tree.

    <button type="button" class="btn osl-tree-action" data-tree-id="tree target ID" data-tree-action="tree action function" >
          <i class="fa fa-list"></i>Select
    </button>
 
    In data-tree-id, input the target ID where the tree is created.
    In data-tree-action, enter which action function to call in the tree when the current button is clicked.
    For example, for registration, enter data-tree-action="insert".
```
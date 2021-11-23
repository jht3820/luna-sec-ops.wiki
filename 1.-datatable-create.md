##  1. datatable create

Currently, LUNA SEC-OPS uses Datatable as the most used grid.

      $.osl.datatable.setting(targetId, config)

      @param targetId : Id to create datatable
      @param config : datatable settings
      @return dataTableObject

     The default settings for datatable are as follows:

      var datatableObj = $.osl.datatable.setting(datatabel target Id, {
			data: {
				source: {
					read: {
						url: url to search data to be set in datatable,
					}
				}
			},
			columns: [
				{field: "column key", title: "column name", textAlign: 'center', width: column width value(number) }
			],
			searchColumns: [
                                // Specifying additional search columns
				{field: 'search column key value', title:"column name", searchOrd: Order number in the search list},
			],
			rows:{
                                // Whether to check the checkbox when clicking a row - true, false setting
				clickCheckbox: true
			},
			actionBtn:{
                                "title": "action buttion title name",
                                "width" : action buttion area width value(number)
                                // Set whether to use action as true or false.
                                // Default action button : search, insert, update, delete, click, dblClick
			},
			actionTooltip:{
				// Designate tooltip of action button to be used
                                // Example) "insert":"Register a new project"
			},
			actionFn:{
                                 // Designate the function to be called when clicking the action button
                                 // User-defined function is also specified separately.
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
					// Set the icon of the action button
				 }
			 },
                         callback:{
                                 // Callback after completing datatable init
				 initComplete : function(evt, config){
					
				 },
                                 // callback after completion of ajax
				 ajaxDone: function(evt, list){
                                  
                                 }
                          }
		});

   
## 2. Specify the datatable search area

    <div class="row">
        <div class="col-lg-3 col-md-6 col-sm-12">
            <div class="osl-datatable-search" data-datatable-id="datatable ID"></div>
        </div>
    </div>
    <div class="kt_datatable" id="datatable ID"></div>



Specify data-datatable-id="datatable ID" in the div where the search area will be created. 

In the datatable configuration, the colunm with search:true is automatically set.



## 3. Datatable external button and datatable action function connection

To make a specific action function of the datatable operate when a button outside the datatable is clicked, set as follows.

     <button type="button" class="btn btn-outline-brand" data-datatable-id="datatable ID" data-datatable-action="action function Name"  tabindex="1">
          <i class="fa fa-trash-alt"></i>Delete
     </button>


Specify data-datatable-id="datatable ID" for the button as well.

And enter the function to be operated when the button is clicked into data-datatable-action.

For example, to run an action function called insert, enter data-datatable-action="insert".
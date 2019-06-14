Plan of Action 

Step 1 - Mob the merge of the table view setup from ingredients into the development branch 

Step 2 - split into 2x groups
* NJT - recipes table view 
* CSO - tab bar controller 
* CSO - edit and delete ingredients 

Step 3 - Reach Goals	
* CSO - Filter recipes by % match with current ingredients 
* NJT - Click through to individual recipes 

Notes On Progress

Step 1 
* Merging the table view brought attention to the need to further research navigation controller setup following an issue where adding ingredients, created a new instance of the table view and clicking back would end up going back through every instance of the table view. 
* We want a system where clicking finished or back on the add ingredients page refreshes the instance we have rather than creating a new instance of the table view 
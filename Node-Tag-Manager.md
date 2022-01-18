Documentation to `Beta 0.1.2`

The node tag manager is a system to help organize your nukescripts by giving you the ability to tag different nodes and then process actions on the nodes.  This can be as simple as selecting or deleting the nodes to triggering custom python code

![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/SearchPage.png?raw=true)

***

## Selecting Nodes
When the Selection Mode is set to Selected Items will be shown based on what is currently selected in the node graph.  As you select and deselect items the Selection List will be automatically populated  
![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/SearchPageAnnotated.png?raw=true)

## Searching Tags
![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/TagSearch.png?raw=true)  
To search for tags you will need to change the selection mode to be Tag Search
The tag search gives you the ability to find nodes based on their tags.  As you type in the search it will give you suggestions based on tags that are already present in the current script.  The tags have 3 different highlights on them,  green if the tag matches the search, red if the tag is in the search but not present on the node and grey/white for tags that don't match the search.  

With the search you have some advanced options when checking for tags
* Limit To Selected: Limit the search to only selected nodes
* Class Tag: Enable this if you wish for the nodes Class to be considered a tag in the search
* Case Sensitive: Enable this if you want the tags to need to match the casing you entered
* Exact Match: Enable this if you want the search to only consider exact matches.  IE:  tes will not match test if this is enabled
* Match All: All tags must be found on the nodes if it is to be considered a match
* Use Regex: Use regular expressions for searching tags (Beta not fully functional)
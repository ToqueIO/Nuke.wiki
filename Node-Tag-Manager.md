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

# Actions
![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/TagSetOptions.png?raw=true)
### Set
Pressing the set button will set the given tags on all of the nodes currently in the Selection List. This will replace all of the tags on the nodes unless append is enabled
### Remove
Pressing remove will remove the tags currently in the tag set line from all of the nodes in the Selection List
### Select
Pressing select will select the nodes currently in the Selection list in the node graph.
### Delete
Pressing delete will delete the nodes currently in the Selection List, a warning will be presented to the user before doing so
### Clear
Pressing clear will remove all tags from the nodes currently in the Selection List

All of the above actions can also be triggered from the right click context menu
![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/RightClickOptions.png?raw=true)  
When using the right click menu it will run the chosen action on only the selected items

# Custom Action
On the second tab of the Manager there is a simple script editor which you can use to run custom code on the tag items.
![](https://github.com/ToqueIO/wiki/blob/main/nodeTag/images/CustomAction.png?raw=true)  
From within the Custom Action editor you can reference the items with the selected attributes
* items: All items currently in the Selection List
* selectedItems: All items currently selected in the Selection List

Each item has the following attributes
* name: Name of the tagItem/Node
* node: Instance of the nuke Node
* tags: Tags that are on the node/item

When in the editor you can use the shortcuts
* Ctrl+Backspace: Clears the output
* Ctrl+Enter: Runs the Code,  if there is selected text then it will run only that code
* Ctrl+L: Open the log directory.  Anytime code is run it will save out the output to disk

The Custom Action will save out all of the code you have entered to your .nuke directory so that it is available the next time you use the tool

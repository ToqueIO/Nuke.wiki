The node tag system can be used without the manager and just via python directly within nuke.  This adds immense options for how this can be integrated and implemented into existing pipelines.  This becomes very powerful in template automation as nodes can be tagged and then quickly collected in order to swap them out, change values, or anything else you might want to do without needing to rely on nodes based on their names

***
# Methods
### addTag(node, tag, **kwargs)
This will add the given tag to the given node.  

node (nuke.Node): This is the node in which to add the tag to  
tag (str): This is the tag to add to the node  
**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.addTag(node, 'example')
```
***
### addTags(node, tags, **kwargs)
This will add the given tags to the given node.  

node (nuke.Node): This is the node in which to add the tag to  
tags (list|set|str): this is a list/set of tags to add to the node,  if a string is passed then we will try to get the tags from the string and add those  
**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.addTags(node, ['example', 'set', 'of', 'tags'])
```
***
### removeTag(node, tag, **kwargs)
This will remove the given tag from the given node.  

node (nuke.Node): This is the node in which to add the tag to  
tag (str): This is the tag to remove from the node  
**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.removeTag(node, 'example')
```
***
### removeTags(node, tags, **kwargs)
This will remove the given tags from the given node.  

node (nuke.Node): This is the node in which to add the tag to  
tags (list|set|str): this is a list/set of tags to remove from the node,  if a string is passed then we will try to get the tags from the string and remove those  
**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.removeTags(node, ['example', 'set', 'of', 'tags'])
```
***
### clearTags(node)
This will remove all the tags from the node if there are any present    
  
node (nuke.Node): This is the node in which to remove the tags from  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.clearTags(node)
```
***
### tagNodes(nodes, tags, **kwargs)
This will set the given tags on all of the given nodes.

nodes (list|set): List or set of nodes to set the tags on  
tags (list|set|str): this is a list/set of tags to remove from the node,  if a string is passed then we will try to get the tags from the string  
**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

nodes = nuke.allNodes()
nodeTag.logic.tagNodes(nodes, ['example', 'set', 'of', 'tags'])
```
***
### getTags(node, **kwargs)
Collect all of the tags from the given node

node (nuke.Node): Node to collect the tags from  
classTag (bool|optional):  True if we want to have the nodes Class included as a tag  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
tags = nodeTag.logic.getTags(node)
print(tags)
```
***
### getTagsFromString(tags)
This will take a given string and attempt to extract any tags from it.  This will also validate all of the collected tags to ensure that they conform with the tag rules    

tags (str): This is a formatted string that contains possible tags.  The tags should be separated by any of the following characters [' ', '|', '\n', ',']  
Example Usage  
```python
import nodeTag.logic

tags = nodeTag.logic.getTagsFromString('this,is,a,list,of,example,tags')
print(tags)
```
***
### getTagKnob(node, **kwargs)
This will collect the tag knob from a node and if it doesn't exist will create it if specified to do so  

node (nuke.Node): This is the node in which to collect the knob for  
create (bool|optional): True or False if the knob should be created if one does not yet exist  
Example Usage  
```python
import nodeTag.logic

node = nuke.selectedNode()
tagKnob = nodeTag.logic.getTagsKnob(node, create=True)
```
***
### getTagMatches(node, tag, **kwargs)
This will take a given node and get all tags which match the given tag.  The tag that is given can be in many forms  
  
Exact Match:  
    This will check to see if there is a tag that is an exact match of the given tag while also taking into account the given rules/kwargs  
  
Regex:  
    This will check if the given tag in the form of a regex expression matches any of the tags currently on the node see documentation for regular expressions for valid formatting  
  
Wildcard:  
    If regex is disabled but there is a * in the given tag then the search will use the * as a wildcard. for example if glo* is given and the tags are glow, glowing, globe, flow, snow  then glow, glowing, and globe would be returned as matches  

**kwargs: See common kwargs  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
matchedTags = nodeTag.logic.getTagMatches(node, 'exam')
print(matchedTags)
```
***
### findNodes(tags, **kwargs)
This will search and find all nodes that have the given tags currently in the node graph.  This uses the getTagMatches to determine if there are any matching tags.  See the docstring for the getTagMatches function for more information

tags (list|str|set): This is a list of tags that will be used to search for nodes    
matchAll (bool|optional): True or False if nodes must match all the given tags.  If set to False then as long as one tag matches the node will be considered a match  
default: True    
nodes (set|list|optional): This is a set or list of nodes in which to check for matches. If this is not given then all current nodes will be processed  
default: None  
limitToSelected (bool:optional): True or False if the node collection should be limited to only nodes within the current selection  
default: False  
Example Usage  
```python
import nodeTag.logic

nodes = nodeTag.logic.findNodes(['example', 'tags'])
# or
nodes = nodeTag.logic.findNodes('example')
```
***
### getAllTags(**kwargs)
This will collect all of the tags for all the nodes in the node graph.  If nodes are passed then just the tags for the selected nodes will be returned  
  
nodes (set|list|optional): This is a set or list of nodes in which to collect the tags from  
Example Usage  
```python
import nuke
import nodeTag.logic

tags = nodeTag.logic.getAllTags()
# or
tags = nodeTag.logic.getAllTags(nodes=nuke.selectedNodes())
print(tags)
```
***
### hasTag(node, tag, **kwargs)
Checks to see if the given node had the given tag  
  
node (nuke.Node): node to check  
tag (str): tag to check the node for  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
print(nodeTag.logic.hasTag(node, 'example'))
```
***
### validateTag(tag, **kwargs)
This will take a given tag and see if it is valid to be added to a node.  If the tag cannot be validated and ignore errors is enabled then this will return None if the tag is invalid  
  
The tag validation is done using regular expressions with the regex being defined in the globals but by default will only allow for alpha numeric tags using a reverse re check '[^a-zA-Z0-9_-]'  
  
tag (str): This is the tag in which to validate  
see validateTags docs for available/accepted kwargs  
Example Usage  
```python
import nodeTag.logic

validTag = nodeTag.logic.validateTag('example')
invalidTag = nodeTag.logic.validateTag('(*%$$&()')
```
***
### validateTags(tags, **kwargs)
This will take a given set, list or formatted string of tags and validate them ensuring that they all meet the requirements for being added as a tag.  
  
The tag validation is done using regular expressions with the regex being defined in the globals but by default will only allow for alpha numeric tags using a reverse re check '[^a-zA-Z0-9_-]'  
  
tags (list|set|str): This is a list, set or formatted string of tags to process  
subInvalidTags (bool|optional): This is True or False if invalid characters in the tags should be substituted. This will substitute the invalid characters for a -  
default: False  
ignoreErrors (bool|optional): True or False if invalid tags should be ignored and just removed from the list. By default an error is raised if any invalid tags are found.  With this set to True then any errors will just be logged  
default: False  
Example Usage  
```python
import nodeTag.logic

validTag = nodeTag.logic.validateTags(['example', 'tags'])
invalidTag = nodeTag.logic.validateTags(['example', 'tags', '(*%$$&()'])
```
***
### createKnobs(node)
his will create the required knobs on the node if they are not yet present

node (nuke.Node): This is the node to add the knobs to  
Example Usage  
```python
import nuke
import nodeTag.logic

node = nuke.selectedNode()
nodeTag.logic.createKnobs(node)
```
***
## Common Kwargs
append (bool|optional): True or False if the given tag is to be appended to the nodes tags or if it shall replace the existing tags  
default: False  
create (bool|optional): True or False if we should create the tag knob if one does not yet exist  
default: True  
classTag (bool|optional): True or False if we are to include the nodes class as a tag  
default: False       
caseSensitive (bool|optional): True or False if the tag check should ignore the case of the tags when checking if a tag exists  
default: True   
exactMatch (bool|optional): True or False if the tag should be an exact match to the search query  
default: True  
useRegex (bool|optional): True or False if the tag query given is a regex and should be processed using re  
subInvalidTags (bool|optional): True of False if invalid characters in given tag should be replaced when adding the tag to the node  
default: False  
ignoreErrors (bool|optional): True of False if errors are to be ignored when processing the tag knob  
default: False  
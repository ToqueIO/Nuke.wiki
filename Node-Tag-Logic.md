The node tag system can be used without the manager and just via python directly within nuke.  This adds immense options for how this can be integrated and implemented into existing pipelines.  This becomes very powerful in template automation as nodes can be tagged and then quickly collected in order to swap them out, change values, or anything else you might want to do without needing to rely on nodes based on their names

***
# Methods
### addTag(node, tag, **kwargs)
### addTags(node, tags, **kwargs)
### removeTag(node, tag, **kwargs)
### removeTags(node, tags, **kwargs)
### clearTags(node)
### tagNodes(nodes, tags, **kwargs)
### getTags(node, **kwargs)
### getTagsFromString(tags)
### getTagKnob(node, **kwargs)
### getTagMatches(node, tag, **kwargs)
### findNodes(tags, **kwargs)
### getAllTags(**kwargs)
### hasTag(node, tag, **kwargs)
### validateTag(tag, **kwargs)
### validateTags(tags, **kwargs)
### createKnobs(node)
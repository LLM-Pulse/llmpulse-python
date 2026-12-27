# IntelligenceTaskDocument

The current text of the task, with every edit made to it. Null until status is completed, and always null for product_listing

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | The first heading of the text, or the document&#39;s name when it has none | 
**seo_title** | **str** | Title proposed for search results | 
**seo_description** | **str** | Description proposed for search results | 
**markdown** | **str** | The whole text as Markdown, title included. A chart with the project&#39;s data comes as a table of its figures at the time of the request | 
**html** | **str** | The same text as HTML without scripts, styles or images. The MCP tools leave it out | [optional] 
**revision** | **str** | Which text this is. Send it with PATCH /intelligence_tasks/{id}/document to have the edit refused when the text has changed since. Treat it as opaque text | 
**edited_at** | **datetime** | When someone last edited the document; null while the text is as generated | 

## Example

```python
from llmpulse.models.intelligence_task_document import IntelligenceTaskDocument

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceTaskDocument from a JSON string
intelligence_task_document_instance = IntelligenceTaskDocument.from_json(json)
# print the JSON string representation of the object
print(IntelligenceTaskDocument.to_json())

# convert the object into a dict
intelligence_task_document_dict = intelligence_task_document_instance.to_dict()
# create an instance of IntelligenceTaskDocument from a dict
intelligence_task_document_from_dict = IntelligenceTaskDocument.from_dict(intelligence_task_document_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



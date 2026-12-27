# IntelligenceDocumentUpdateResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**task_id** | **int** |  | 
**title** | **str** | Name of the task | 
**seo_title** | **str** |  | 
**seo_description** | **str** |  | 
**revision** | **str** | Which text the document has now, to send back with an edit. Treat it as opaque text | 
**edited_at** | **datetime** |  | 
**version** | **int** | Number of the version these blocks belong to; null while nothing has been saved | 
**blocks** | [**List[IntelligenceDocumentBlock]**](IntelligenceDocumentBlock.md) |  | 
**request_id** | **str** |  | [optional] 
**changed** | **bool** | Whether the text or the SEO fields changed. blocks holds only the blocks this edit wrote | 

## Example

```python
from llmpulse.models.intelligence_document_update_response import IntelligenceDocumentUpdateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceDocumentUpdateResponse from a JSON string
intelligence_document_update_response_instance = IntelligenceDocumentUpdateResponse.from_json(json)
# print the JSON string representation of the object
print(IntelligenceDocumentUpdateResponse.to_json())

# convert the object into a dict
intelligence_document_update_response_dict = intelligence_document_update_response_instance.to_dict()
# create an instance of IntelligenceDocumentUpdateResponse from a dict
intelligence_document_update_response_from_dict = IntelligenceDocumentUpdateResponse.from_dict(intelligence_document_update_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



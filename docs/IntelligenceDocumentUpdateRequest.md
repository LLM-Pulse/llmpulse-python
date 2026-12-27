# IntelligenceDocumentUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**revision** | **str** | The revision as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) if what it changes has changed since | [optional] 
**changes** | [**List[IntelligenceDocumentUpdateRequestChangesInner]**](IntelligenceDocumentUpdateRequestChangesInner.md) | Edits of single blocks. replace and delete take id; insert puts markdown after the block in after (\&quot;start\&quot; for the top, the end without it) | [optional] 
**markdown** | **str** | The whole new text, title included. Not with changes | [optional] 
**seo_title** | **str** | Empty clears it | [optional] 
**seo_description** | **str** | Empty clears it | [optional] 
**restore_version** | **int** | Number of the version to put back, as a new version. Not with other text | [optional] 
**version_name** | **str** | Name for the version this edit leaves, or for the one in version. Empty clears it | [optional] 
**version** | **int** | Number of the version version_name names | [optional] 

## Example

```python
from llmpulse.models.intelligence_document_update_request import IntelligenceDocumentUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceDocumentUpdateRequest from a JSON string
intelligence_document_update_request_instance = IntelligenceDocumentUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(IntelligenceDocumentUpdateRequest.to_json())

# convert the object into a dict
intelligence_document_update_request_dict = intelligence_document_update_request_instance.to_dict()
# create an instance of IntelligenceDocumentUpdateRequest from a dict
intelligence_document_update_request_from_dict = IntelligenceDocumentUpdateRequest.from_dict(intelligence_document_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



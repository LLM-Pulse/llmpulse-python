# IntelligenceDocumentUpdateRequestChangesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**id** | **str** |  | [optional] 
**after** | **str** |  | [optional] 
**markdown** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.intelligence_document_update_request_changes_inner import IntelligenceDocumentUpdateRequestChangesInner

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceDocumentUpdateRequestChangesInner from a JSON string
intelligence_document_update_request_changes_inner_instance = IntelligenceDocumentUpdateRequestChangesInner.from_json(json)
# print the JSON string representation of the object
print(IntelligenceDocumentUpdateRequestChangesInner.to_json())

# convert the object into a dict
intelligence_document_update_request_changes_inner_dict = intelligence_document_update_request_changes_inner_instance.to_dict()
# create an instance of IntelligenceDocumentUpdateRequestChangesInner from a dict
intelligence_document_update_request_changes_inner_from_dict = IntelligenceDocumentUpdateRequestChangesInner.from_dict(intelligence_document_update_request_changes_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



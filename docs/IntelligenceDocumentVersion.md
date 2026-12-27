# IntelligenceDocumentVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **int** |  | 
**name** | **str** |  | 
**origin** | **str** | What left the text like this. generated is a generation, hand an edit in the app, agent a change of the document&#39;s agent, api an edit through the API or an AI assistant, restored an earlier version put back, and copy the text a copied document started with | 
**author_user_id** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from llmpulse.models.intelligence_document_version import IntelligenceDocumentVersion

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceDocumentVersion from a JSON string
intelligence_document_version_instance = IntelligenceDocumentVersion.from_json(json)
# print the JSON string representation of the object
print(IntelligenceDocumentVersion.to_json())

# convert the object into a dict
intelligence_document_version_dict = intelligence_document_version_instance.to_dict()
# create an instance of IntelligenceDocumentVersion from a dict
intelligence_document_version_from_dict = IntelligenceDocumentVersion.from_dict(intelligence_document_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



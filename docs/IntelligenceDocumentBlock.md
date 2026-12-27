# IntelligenceDocumentBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Names the block in an edit | 
**type** | **str** | heading, paragraph, list, table, quote, code or divider, or data for a chart with the project&#39;s data | 
**markdown** | **str** |  | 

## Example

```python
from llmpulse.models.intelligence_document_block import IntelligenceDocumentBlock

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceDocumentBlock from a JSON string
intelligence_document_block_instance = IntelligenceDocumentBlock.from_json(json)
# print the JSON string representation of the object
print(IntelligenceDocumentBlock.to_json())

# convert the object into a dict
intelligence_document_block_dict = intelligence_document_block_instance.to_dict()
# create an instance of IntelligenceDocumentBlock from a dict
intelligence_document_block_from_dict = IntelligenceDocumentBlock.from_dict(intelligence_document_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



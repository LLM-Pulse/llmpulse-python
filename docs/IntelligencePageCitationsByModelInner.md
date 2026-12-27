# IntelligencePageCitationsByModelInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** |  | 
**cited_answers** | **int** |  | 
**answers** | **int** |  | 

## Example

```python
from llmpulse.models.intelligence_page_citations_by_model_inner import IntelligencePageCitationsByModelInner

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligencePageCitationsByModelInner from a JSON string
intelligence_page_citations_by_model_inner_instance = IntelligencePageCitationsByModelInner.from_json(json)
# print the JSON string representation of the object
print(IntelligencePageCitationsByModelInner.to_json())

# convert the object into a dict
intelligence_page_citations_by_model_inner_dict = intelligence_page_citations_by_model_inner_instance.to_dict()
# create an instance of IntelligencePageCitationsByModelInner from a dict
intelligence_page_citations_by_model_inner_from_dict = IntelligencePageCitationsByModelInner.from_dict(intelligence_page_citations_by_model_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



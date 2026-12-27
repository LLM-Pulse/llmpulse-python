# IntelligencePageCitationsBefore

The same count for the 4 weeks up to published_on, 3 months for projects tracked monthly; answers is 0 when there were none then, and before is null once the page is over six months old

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **date** |  | 
**to** | **date** |  | 
**cited_answers** | **int** |  | 
**answers** | **int** |  | 
**citation_rate** | **float** |  | 

## Example

```python
from llmpulse.models.intelligence_page_citations_before import IntelligencePageCitationsBefore

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligencePageCitationsBefore from a JSON string
intelligence_page_citations_before_instance = IntelligencePageCitationsBefore.from_json(json)
# print the JSON string representation of the object
print(IntelligencePageCitationsBefore.to_json())

# convert the object into a dict
intelligence_page_citations_before_dict = intelligence_page_citations_before_instance.to_dict()
# create an instance of IntelligencePageCitationsBefore from a dict
intelligence_page_citations_before_from_dict = IntelligencePageCitationsBefore.from_dict(intelligence_page_citations_before_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



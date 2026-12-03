# FactCheckFindingResponseAllOfPages


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**ownership** | **str** |  | [optional] 
**verdict** | **str** | states_wrong: the page states the error; both: it states the error and the truth | [optional] 
**cited_in** | **int** | Answers that cite the page next to the error | [optional] 
**quote** | **str** |  | [optional] 
**action** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response_all_of_pages import FactCheckFindingResponseAllOfPages

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponseAllOfPages from a JSON string
fact_check_finding_response_all_of_pages_instance = FactCheckFindingResponseAllOfPages.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponseAllOfPages.to_json())

# convert the object into a dict
fact_check_finding_response_all_of_pages_dict = fact_check_finding_response_all_of_pages_instance.to_dict()
# create an instance of FactCheckFindingResponseAllOfPages from a dict
fact_check_finding_response_all_of_pages_from_dict = FactCheckFindingResponseAllOfPages.from_dict(fact_check_finding_response_all_of_pages_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



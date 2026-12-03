# FactCheckFindingsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**filters** | [**FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md) |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** |  | 
**data** | [**List[FactCheckFindingsResponseDataInner]**](FactCheckFindingsResponseDataInner.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_findings_response import FactCheckFindingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingsResponse from a JSON string
fact_check_findings_response_instance = FactCheckFindingsResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingsResponse.to_json())

# convert the object into a dict
fact_check_findings_response_dict = fact_check_findings_response_instance.to_dict()
# create an instance of FactCheckFindingsResponse from a dict
fact_check_findings_response_from_dict = FactCheckFindingsResponse.from_dict(fact_check_findings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# FactCheckRunsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] 
**filters** | [**FactCheckRunsResponseFilters**](FactCheckRunsResponseFilters.md) |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** |  | 
**data** | [**List[FactCheckRun]**](FactCheckRun.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_runs_response import FactCheckRunsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckRunsResponse from a JSON string
fact_check_runs_response_instance = FactCheckRunsResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckRunsResponse.to_json())

# convert the object into a dict
fact_check_runs_response_dict = fact_check_runs_response_instance.to_dict()
# create an instance of FactCheckRunsResponse from a dict
fact_check_runs_response_from_dict = FactCheckRunsResponse.from_dict(fact_check_runs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



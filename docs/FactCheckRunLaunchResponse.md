# FactCheckRunLaunchResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run** | [**FactCheckRun**](FactCheckRun.md) |  | 
**quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_run_launch_response import FactCheckRunLaunchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckRunLaunchResponse from a JSON string
fact_check_run_launch_response_instance = FactCheckRunLaunchResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckRunLaunchResponse.to_json())

# convert the object into a dict
fact_check_run_launch_response_dict = fact_check_run_launch_response_instance.to_dict()
# create an instance of FactCheckRunLaunchResponse from a dict
fact_check_run_launch_response_from_dict = FactCheckRunLaunchResponse.from_dict(fact_check_run_launch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



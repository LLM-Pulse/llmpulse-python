# FactCheckRunLaunchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** | The project id to check | 
**mode** | **str** | website (default) checks against the brand&#39;s website facts; fact_sheet checks against a custom fact sheet (requires fact_sheet_id) | [optional] [default to 'website']
**fact_sheet_id** | **int** | Required when mode is fact_sheet. Id from GET /fact_check/sheets | [optional] 
**refresh_facts** | **bool** | When mode is website, force re-reading facts from the brand&#39;s website even if facts were read within the last 14 days | [optional] [default to False]

## Example

```python
from llmpulse.models.fact_check_run_launch_request import FactCheckRunLaunchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckRunLaunchRequest from a JSON string
fact_check_run_launch_request_instance = FactCheckRunLaunchRequest.from_json(json)
# print the JSON string representation of the object
print(FactCheckRunLaunchRequest.to_json())

# convert the object into a dict
fact_check_run_launch_request_dict = fact_check_run_launch_request_instance.to_dict()
# create an instance of FactCheckRunLaunchRequest from a dict
fact_check_run_launch_request_from_dict = FactCheckRunLaunchRequest.from_dict(fact_check_run_launch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



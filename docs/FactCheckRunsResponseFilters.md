# FactCheckRunsResponseFilters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mode** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**fact_sheet_id** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_runs_response_filters import FactCheckRunsResponseFilters

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckRunsResponseFilters from a JSON string
fact_check_runs_response_filters_instance = FactCheckRunsResponseFilters.from_json(json)
# print the JSON string representation of the object
print(FactCheckRunsResponseFilters.to_json())

# convert the object into a dict
fact_check_runs_response_filters_dict = fact_check_runs_response_filters_instance.to_dict()
# create an instance of FactCheckRunsResponseFilters from a dict
fact_check_runs_response_filters_from_dict = FactCheckRunsResponseFilters.from_dict(fact_check_runs_response_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



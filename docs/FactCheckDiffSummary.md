# FactCheckDiffSummary

Confirmed findings diff vs previous run; null on first run

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**previous_run_id** | **int** |  | 
**accuracy_delta** | **float** |  | [optional] 
**new** | **int** |  | 
**persists** | **int** |  | 
**resolved** | **int** |  | 

## Example

```python
from llmpulse.models.fact_check_diff_summary import FactCheckDiffSummary

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckDiffSummary from a JSON string
fact_check_diff_summary_instance = FactCheckDiffSummary.from_json(json)
# print the JSON string representation of the object
print(FactCheckDiffSummary.to_json())

# convert the object into a dict
fact_check_diff_summary_dict = fact_check_diff_summary_instance.to_dict()
# create an instance of FactCheckDiffSummary from a dict
fact_check_diff_summary_from_dict = FactCheckDiffSummary.from_dict(fact_check_diff_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# FactCheckSummaryResponseFirstCheck

Answers checked so far out of every answer queued, project-wide (the fact sheet's alone with fact_sheet_id)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked** | **int** |  | [optional] 
**total** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_summary_response_first_check import FactCheckSummaryResponseFirstCheck

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSummaryResponseFirstCheck from a JSON string
fact_check_summary_response_first_check_instance = FactCheckSummaryResponseFirstCheck.from_json(json)
# print the JSON string representation of the object
print(FactCheckSummaryResponseFirstCheck.to_json())

# convert the object into a dict
fact_check_summary_response_first_check_dict = fact_check_summary_response_first_check_instance.to_dict()
# create an instance of FactCheckSummaryResponseFirstCheck from a dict
fact_check_summary_response_first_check_from_dict = FactCheckSummaryResponseFirstCheck.from_dict(fact_check_summary_response_first_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



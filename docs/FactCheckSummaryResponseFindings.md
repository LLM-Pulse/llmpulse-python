# FactCheckSummaryResponseFindings

Findings with answers in the window, by status

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**confirmed** | **int** |  | [optional] 
**partly_true** | **int** |  | [optional] 
**not_error** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_summary_response_findings import FactCheckSummaryResponseFindings

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSummaryResponseFindings from a JSON string
fact_check_summary_response_findings_instance = FactCheckSummaryResponseFindings.from_json(json)
# print the JSON string representation of the object
print(FactCheckSummaryResponseFindings.to_json())

# convert the object into a dict
fact_check_summary_response_findings_dict = fact_check_summary_response_findings_instance.to_dict()
# create an instance of FactCheckSummaryResponseFindings from a dict
fact_check_summary_response_findings_from_dict = FactCheckSummaryResponseFindings.from_dict(fact_check_summary_response_findings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



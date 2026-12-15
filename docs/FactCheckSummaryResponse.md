# FactCheckSummaryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**enabled** | **bool** |  | 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**run** | [**FactCheckRun**](FactCheckRun.md) |  | [optional] 
**in_flight_run** | [**FactCheckRun**](FactCheckRun.md) |  | [optional] 
**quota** | [**FactCheckQuota**](FactCheckQuota.md) |  | [optional] 
**model** | **str** |  | [optional] 
**facts_status** | **str** |  | [optional] 
**facts_refreshed_at** | **datetime** |  | [optional] 
**answers_checked** | **int** |  | 
**answers_with_error** | **int** |  | [optional] 
**accuracy** | **float** |  | 
**findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**pages_stating_errors** | **int** |  | [optional] 
**diff** | [**FactCheckDiffSummary**](FactCheckDiffSummary.md) |  | [optional] 
**app_url** | **str** |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_summary_response import FactCheckSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckSummaryResponse from a JSON string
fact_check_summary_response_instance = FactCheckSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckSummaryResponse.to_json())

# convert the object into a dict
fact_check_summary_response_dict = fact_check_summary_response_instance.to_dict()
# create an instance of FactCheckSummaryResponse from a dict
fact_check_summary_response_from_dict = FactCheckSummaryResponse.from_dict(fact_check_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



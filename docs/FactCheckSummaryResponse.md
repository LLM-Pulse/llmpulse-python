# FactCheckSummaryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false every count is zero. | 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**var_from** | **date** |  | 
**to** | **date** |  | 
**model** | **str** | The AI model the counts are narrowed to, or null for all | [optional] 
**facts_status** | **str** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet | [optional] 
**facts_refreshed_at** | **datetime** |  | [optional] 
**first_results_at** | **datetime** | When the first check against the website finished. Null until then, and for a fact sheet. | [optional] 
**first_check** | [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  | [optional] 
**answers_checked** | **int** | Answers checked in the window | 
**answers_with_error** | **int** | Checked answers holding at least one confirmed error | [optional] 
**accuracy** | **float** | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. | 
**answers_waiting** | **int** | Answers queued for a check, project-wide | [optional] 
**findings_verifying** | **int** | Findings waiting for the second pass against the live site, project-wide | [optional] 
**findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**pages_stating_errors** | **int** | Cited pages that state a confirmed error seen in the window | [optional] 
**granularity** | **str** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off | [optional] 
**accuracy_series** | [**List[FactCheckSeriesPoint]**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers | 
**app_url** | **str** | The Fact Check page in the app | [optional] 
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



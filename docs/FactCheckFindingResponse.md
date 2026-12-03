# FactCheckFindingResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**title** | **str** | What the AI answers say | 
**truth** | **str** | What is true, from the brand&#39;s facts | [optional] 
**topic** | **str** |  | 
**severity** | **str** |  | 
**status** | **str** |  | 
**fixed_at** | **datetime** | When someone marked the source of the error fixed | [optional] 
**project_id** | **int** |  | 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**explanation** | **str** | Why the claim is wrong | [optional] 
**evidence_quote** | **str** | What the brand&#39;s site says | [optional] 
**evidence_url** | **str** |  | [optional] 
**outdated** | **bool** | The claim was true once; the site has since changed | [optional] 
**first_seen_at** | **datetime** |  | [optional] 
**last_seen_at** | **datetime** |  | [optional] 
**own_site** | **bool** | A page of the brand&#39;s own site states it | [optional] 
**fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] 
**answers** | **int** | Answers in the window that repeat it | 
**share** | **float** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**models** | [**List[FactCheckFindingResponseAllOfModels]**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time | 
**examples** | [**List[FactCheckFindingResponseAllOfExamples]**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) | 
**pages_checked** | **bool** | False while the cited pages are still being read | [optional] 
**pages** | [**List[FactCheckFindingResponseAllOfPages]**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error | 
**granularity** | **str** | The tracking period of series: day, week or month; null for a not_error finding | [optional] 
**series** | [**List[FactCheckSeriesPoint]**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period | 
**fix_impact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional] 
**app_url** | **str** |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response import FactCheckFindingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponse from a JSON string
fact_check_finding_response_instance = FactCheckFindingResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponse.to_json())

# convert the object into a dict
fact_check_finding_response_dict = fact_check_finding_response_instance.to_dict()
# create an instance of FactCheckFindingResponse from a dict
fact_check_finding_response_from_dict = FactCheckFindingResponse.from_dict(fact_check_finding_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



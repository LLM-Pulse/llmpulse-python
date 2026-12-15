# FactCheckFindingResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**title** | **str** |  | 
**truth** | **str** |  | [optional] 
**topic** | **str** |  | 
**severity** | **str** |  | 
**status** | **str** |  | 
**project_id** | **int** |  | 
**run_id** | **int** |  | [optional] 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**diff_status** | **str** |  | [optional] 
**explanation** | **str** |  | [optional] 
**evidence_quote** | **str** |  | [optional] 
**evidence_url** | **str** |  | [optional] 
**outdated** | **bool** |  | [optional] 
**first_seen_at** | **datetime** |  | [optional] 
**last_seen_at** | **datetime** |  | [optional] 
**own_site** | **bool** |  | [optional] 
**fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] 
**answers** | **int** |  | 
**share** | **float** |  | 
**models** | [**List[FactCheckFindingResponseAllOfModels]**](FactCheckFindingResponseAllOfModels.md) |  | 
**examples** | [**List[FactCheckFindingResponseAllOfExamples]**](FactCheckFindingResponseAllOfExamples.md) |  | 
**pages_checked** | **bool** |  | [optional] 
**pages** | [**List[FactCheckFindingResponseAllOfPages]**](FactCheckFindingResponseAllOfPages.md) |  | 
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



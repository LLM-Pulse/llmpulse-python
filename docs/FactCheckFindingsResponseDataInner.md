# FactCheckFindingsResponseDataInner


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
**answers** | **int** | Answers in the window that repeat it | 
**share** | **float** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**last_seen_at** | **datetime** | The latest answer in the window that repeats it | [optional] 
**own_site** | **bool** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional] 
**fact_id** | **int** | The fact it contradicts (GET /fact_check/facts) | [optional] 
**app_url** | **str** | The finding&#39;s page in the app | [optional] 

## Example

```python
from llmpulse.models.fact_check_findings_response_data_inner import FactCheckFindingsResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingsResponseDataInner from a JSON string
fact_check_findings_response_data_inner_instance = FactCheckFindingsResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingsResponseDataInner.to_json())

# convert the object into a dict
fact_check_findings_response_data_inner_dict = fact_check_findings_response_data_inner_instance.to_dict()
# create an instance of FactCheckFindingsResponseDataInner from a dict
fact_check_findings_response_data_inner_from_dict = FactCheckFindingsResponseDataInner.from_dict(fact_check_findings_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



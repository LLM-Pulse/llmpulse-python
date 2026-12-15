# FactCheckFactsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**enabled** | **bool** |  | 
**fact_sheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**max_facts** | **int** |  | [optional] 
**facts_status** | **str** |  | [optional] 
**facts_refreshed_at** | **datetime** |  | [optional] 
**total** | **int** |  | 
**data** | [**List[FactCheckFact]**](FactCheckFact.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_facts_response import FactCheckFactsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFactsResponse from a JSON string
fact_check_facts_response_instance = FactCheckFactsResponse.from_json(json)
# print the JSON string representation of the object
print(FactCheckFactsResponse.to_json())

# convert the object into a dict
fact_check_facts_response_dict = fact_check_facts_response_instance.to_dict()
# create an instance of FactCheckFactsResponse from a dict
fact_check_facts_response_from_dict = FactCheckFactsResponse.from_dict(fact_check_facts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



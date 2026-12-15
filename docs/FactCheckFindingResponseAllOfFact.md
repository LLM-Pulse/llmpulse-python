# FactCheckFindingResponseAllOfFact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**statement** | **str** |  | 
**topic** | **str** |  | 
**status** | **str** |  | 
**period** | **str** |  | [optional] 
**origin** | **str** |  | 
**team** | **bool** |  | 
**source_url** | **str** |  | [optional] 
**observed_on** | **date** |  | [optional] 
**original_statement** | **str** |  | [optional] 
**conflict_key** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.fact_check_finding_response_all_of_fact import FactCheckFindingResponseAllOfFact

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFindingResponseAllOfFact from a JSON string
fact_check_finding_response_all_of_fact_instance = FactCheckFindingResponseAllOfFact.from_json(json)
# print the JSON string representation of the object
print(FactCheckFindingResponseAllOfFact.to_json())

# convert the object into a dict
fact_check_finding_response_all_of_fact_dict = fact_check_finding_response_all_of_fact_instance.to_dict()
# create an instance of FactCheckFindingResponseAllOfFact from a dict
fact_check_finding_response_all_of_fact_from_dict = FactCheckFindingResponseAllOfFact.from_dict(fact_check_finding_response_all_of_fact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



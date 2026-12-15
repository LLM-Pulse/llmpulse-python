# FactCheckFact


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
from llmpulse.models.fact_check_fact import FactCheckFact

# TODO update the JSON string below
json = "{}"
# create an instance of FactCheckFact from a JSON string
fact_check_fact_instance = FactCheckFact.from_json(json)
# print the JSON string representation of the object
print(FactCheckFact.to_json())

# convert the object into a dict
fact_check_fact_dict = fact_check_fact_instance.to_dict()
# create an instance of FactCheckFact from a dict
fact_check_fact_from_dict = FactCheckFact.from_dict(fact_check_fact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



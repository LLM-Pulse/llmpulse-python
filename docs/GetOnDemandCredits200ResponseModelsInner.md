# GetOnDemandCredits200ResponseModelsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**label** | **str** |  | 
**tier** | **str** |  | 
**credits** | **int** |  | 
**max_prompt_length** | **int** |  | 

## Example

```python
from llmpulse.models.get_on_demand_credits200_response_models_inner import GetOnDemandCredits200ResponseModelsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetOnDemandCredits200ResponseModelsInner from a JSON string
get_on_demand_credits200_response_models_inner_instance = GetOnDemandCredits200ResponseModelsInner.from_json(json)
# print the JSON string representation of the object
print(GetOnDemandCredits200ResponseModelsInner.to_json())

# convert the object into a dict
get_on_demand_credits200_response_models_inner_dict = get_on_demand_credits200_response_models_inner_instance.to_dict()
# create an instance of GetOnDemandCredits200ResponseModelsInner from a dict
get_on_demand_credits200_response_models_inner_from_dict = GetOnDemandCredits200ResponseModelsInner.from_dict(get_on_demand_credits200_response_models_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



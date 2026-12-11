# OnDemandItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**batch_id** | **int** |  | 
**prompt_index** | **int** |  | 
**run_index** | **int** |  | 
**prompt** | **str** |  | 
**model** | **str** |  | 
**country_code** | **str** |  | 
**language_code** | **str** |  | 
**status** | **str** |  | 
**credits_cost** | **int** |  | 
**credit_state** | **str** |  | 
**raw_response** | **str** |  | 
**citations** | **List[Dict[str, object]]** |  | 
**fan_out_queries** | **List[str]** |  | 
**shopping_products** | **List[Dict[str, object]]** |  | 
**local_businesses** | **List[Dict[str, object]]** |  | 
**ads** | **List[Dict[str, object]]** |  | 
**mentions** | **Dict[str, object]** |  | 
**error_code** | **str** |  | 
**duration** | **float** |  | 
**executed_at** | **datetime** |  | 

## Example

```python
from llmpulse.models.on_demand_item import OnDemandItem

# TODO update the JSON string below
json = "{}"
# create an instance of OnDemandItem from a JSON string
on_demand_item_instance = OnDemandItem.from_json(json)
# print the JSON string representation of the object
print(OnDemandItem.to_json())

# convert the object into a dict
on_demand_item_dict = on_demand_item_instance.to_dict()
# create an instance of OnDemandItem from a dict
on_demand_item_from_dict = OnDemandItem.from_dict(on_demand_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



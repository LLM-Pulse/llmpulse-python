# GetOnDemandBatchResults200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_id** | **int** |  | 
**batch_status** | **str** |  | 
**page** | **int** |  | 
**per_page** | **int** |  | 
**total** | **int** |  | 
**data** | [**List[OnDemandItem]**](OnDemandItem.md) |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_on_demand_batch_results200_response import GetOnDemandBatchResults200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetOnDemandBatchResults200Response from a JSON string
get_on_demand_batch_results200_response_instance = GetOnDemandBatchResults200Response.from_json(json)
# print the JSON string representation of the object
print(GetOnDemandBatchResults200Response.to_json())

# convert the object into a dict
get_on_demand_batch_results200_response_dict = get_on_demand_batch_results200_response_instance.to_dict()
# create an instance of GetOnDemandBatchResults200Response from a dict
get_on_demand_batch_results200_response_from_dict = GetOnDemandBatchResults200Response.from_dict(get_on_demand_batch_results200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



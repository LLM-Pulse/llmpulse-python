# ListOnDemandBatches200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** |  | 
**per_page** | **int** |  | 
**total** | **int** |  | 
**data** | [**List[OnDemandBatch]**](OnDemandBatch.md) |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.list_on_demand_batches200_response import ListOnDemandBatches200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListOnDemandBatches200Response from a JSON string
list_on_demand_batches200_response_instance = ListOnDemandBatches200Response.from_json(json)
# print the JSON string representation of the object
print(ListOnDemandBatches200Response.to_json())

# convert the object into a dict
list_on_demand_batches200_response_dict = list_on_demand_batches200_response_instance.to_dict()
# create an instance of ListOnDemandBatches200Response from a dict
list_on_demand_batches200_response_from_dict = ListOnDemandBatches200Response.from_dict(list_on_demand_batches200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



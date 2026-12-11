# GetOnDemandBatch200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**status** | **str** |  | 
**project_id** | **int** |  | 
**models** | **List[str]** |  | 
**runs** | **int** |  | 
**country_code** | **str** |  | 
**language_code** | **str** |  | 
**items_count** | **int** |  | 
**completed_count** | **int** |  | 
**failed_count** | **int** |  | 
**pending_count** | **int** |  | 
**progress_percent** | **int** |  | 
**credits_reserved** | **int** |  | 
**credits_charged** | **int** |  | 
**credits_refunded** | **int** |  | 
**credit_month** | **date** |  | 
**metadata** | **Dict[str, object]** |  | 
**webhook_url** | **str** |  | 
**expires_at** | **datetime** |  | 
**completed_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_on_demand_batch200_response import GetOnDemandBatch200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetOnDemandBatch200Response from a JSON string
get_on_demand_batch200_response_instance = GetOnDemandBatch200Response.from_json(json)
# print the JSON string representation of the object
print(GetOnDemandBatch200Response.to_json())

# convert the object into a dict
get_on_demand_batch200_response_dict = get_on_demand_batch200_response_instance.to_dict()
# create an instance of GetOnDemandBatch200Response from a dict
get_on_demand_batch200_response_from_dict = GetOnDemandBatch200Response.from_dict(get_on_demand_batch200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



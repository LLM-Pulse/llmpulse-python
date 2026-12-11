# OnDemandBatchCreated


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
**replayed** | **bool** |  | 
**webhook_secret** | **str** | Secret that signs the &#x60;webhook_url&#x60; callback of this batch (&#x60;X-LLMPulse-Signature&#x60; is &#x60;sha256&#x3D;&#x60; plus the hex HMAC-SHA256 of the raw request body with this secret). Returned only by this call; &#x60;null&#x60; without &#x60;webhook_url&#x60;. | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.on_demand_batch_created import OnDemandBatchCreated

# TODO update the JSON string below
json = "{}"
# create an instance of OnDemandBatchCreated from a JSON string
on_demand_batch_created_instance = OnDemandBatchCreated.from_json(json)
# print the JSON string representation of the object
print(OnDemandBatchCreated.to_json())

# convert the object into a dict
on_demand_batch_created_dict = on_demand_batch_created_instance.to_dict()
# create an instance of OnDemandBatchCreated from a dict
on_demand_batch_created_from_dict = OnDemandBatchCreated.from_dict(on_demand_batch_created_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



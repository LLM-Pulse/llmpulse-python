# OnDemandBatch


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

## Example

```python
from llmpulse.models.on_demand_batch import OnDemandBatch

# TODO update the JSON string below
json = "{}"
# create an instance of OnDemandBatch from a JSON string
on_demand_batch_instance = OnDemandBatch.from_json(json)
# print the JSON string representation of the object
print(OnDemandBatch.to_json())

# convert the object into a dict
on_demand_batch_dict = on_demand_batch_instance.to_dict()
# create an instance of OnDemandBatch from a dict
on_demand_batch_from_dict = OnDemandBatch.from_dict(on_demand_batch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



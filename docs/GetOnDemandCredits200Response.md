# GetOnDemandCredits200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**unlimited** | **bool** |  | 
**soft_cap_enabled** | **bool** |  | 
**month** | **date** |  | 
**resets_at** | **datetime** |  | 
**allowance** | **int** |  | 
**used** | **int** |  | 
**reserved** | **int** |  | 
**remaining** | **int** |  | 
**overage** | **int** | Credits reserved past the allowance under a soft cap in this calendar month. | 
**monthly_allowance** | **int** | Credits agreed with sales for this calendar month, renewed at resets_at. Null when unlimited. | 
**pack_allowance** | **int** | Credit-pack credits for the current pack period, prorated when the pack was bought partway through it. 0 outside a paid pack period. | 
**pack_used** | **int** |  | 
**pack_reserved** | **int** |  | 
**pack_period_start** | **datetime** |  | 
**pack_period_end** | **datetime** | When the pack credits of this period end. The next period&#39;s credits are granted once its renewal is paid. | 
**models** | [**List[GetOnDemandCredits200ResponseModelsInner]**](GetOnDemandCredits200ResponseModelsInner.md) |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_on_demand_credits200_response import GetOnDemandCredits200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetOnDemandCredits200Response from a JSON string
get_on_demand_credits200_response_instance = GetOnDemandCredits200Response.from_json(json)
# print the JSON string representation of the object
print(GetOnDemandCredits200Response.to_json())

# convert the object into a dict
get_on_demand_credits200_response_dict = get_on_demand_credits200_response_instance.to_dict()
# create an instance of GetOnDemandCredits200Response from a dict
get_on_demand_credits200_response_from_dict = GetOnDemandCredits200Response.from_dict(get_on_demand_credits200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# GetAccount200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | **str** | Plan key (starter, growth, scale, ...). Absent for a key limited to some projects. | [optional] 
**plan_name** | **str** | Display name of the plan to show people (e.g. Scale++ for the scaleplusplus key). Absent for a key limited to some projects. | [optional] 
**tracking_frequency** | **str** | How often prompts run (weekly, daily, monthly, ...) | [optional] 
**role** | **str** | Whether the key belongs to the account owner or a team member | [optional] 
**api_key_project_ids** | **List[int]** | The projects the calling API key is limited to; null for a key that sees the whole account, and for OAuth | [optional] 
**api_key_expires_at** | **datetime** | When the calling API key stops working; null for a key that never expires, and for OAuth | [optional] 
**subscription** | [**GetAccount200ResponseSubscription**](GetAccount200ResponseSubscription.md) |  | [optional] 
**limits** | [**GetAccount200ResponseLimits**](GetAccount200ResponseLimits.md) |  | [optional] 
**rate_limits** | [**GetAccount200ResponseRateLimits**](GetAccount200ResponseRateLimits.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.get_account200_response import GetAccount200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetAccount200Response from a JSON string
get_account200_response_instance = GetAccount200Response.from_json(json)
# print the JSON string representation of the object
print(GetAccount200Response.to_json())

# convert the object into a dict
get_account200_response_dict = get_account200_response_instance.to_dict()
# create an instance of GetAccount200Response from a dict
get_account200_response_from_dict = GetAccount200Response.from_dict(get_account200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



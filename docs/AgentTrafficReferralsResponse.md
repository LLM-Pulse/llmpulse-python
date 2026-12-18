# AgentTrafficReferralsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**tier** | **str** |  | [optional] 
**clamped** | **bool** |  | [optional] 
**totals** | [**AgentTrafficReferralsResponseTotals**](AgentTrafficReferralsResponseTotals.md) |  | [optional] 
**data** | [**List[AgentTrafficReferralOperator]**](AgentTrafficReferralOperator.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_referrals_response import AgentTrafficReferralsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficReferralsResponse from a JSON string
agent_traffic_referrals_response_instance = AgentTrafficReferralsResponse.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficReferralsResponse.to_json())

# convert the object into a dict
agent_traffic_referrals_response_dict = agent_traffic_referrals_response_instance.to_dict()
# create an instance of AgentTrafficReferralsResponse from a dict
agent_traffic_referrals_response_from_dict = AgentTrafficReferralsResponse.from_dict(agent_traffic_referrals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



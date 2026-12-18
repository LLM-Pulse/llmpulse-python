# AgentTrafficReferralOperator


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **str** |  | [optional] 
**bot_requests** | **int** |  | [optional] 
**human_referrals** | **int** |  | [optional] 
**ratio_bot_to_human** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_referral_operator import AgentTrafficReferralOperator

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficReferralOperator from a JSON string
agent_traffic_referral_operator_instance = AgentTrafficReferralOperator.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficReferralOperator.to_json())

# convert the object into a dict
agent_traffic_referral_operator_dict = agent_traffic_referral_operator_instance.to_dict()
# create an instance of AgentTrafficReferralOperator from a dict
agent_traffic_referral_operator_from_dict = AgentTrafficReferralOperator.from_dict(agent_traffic_referral_operator_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



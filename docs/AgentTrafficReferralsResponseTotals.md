# AgentTrafficReferralsResponseTotals


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_bot_requests** | **int** |  | [optional] 
**human_referrals** | **int** |  | [optional] 
**unique_urls** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_referrals_response_totals import AgentTrafficReferralsResponseTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficReferralsResponseTotals from a JSON string
agent_traffic_referrals_response_totals_instance = AgentTrafficReferralsResponseTotals.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficReferralsResponseTotals.to_json())

# convert the object into a dict
agent_traffic_referrals_response_totals_dict = agent_traffic_referrals_response_totals_instance.to_dict()
# create an instance of AgentTrafficReferralsResponseTotals from a dict
agent_traffic_referrals_response_totals_from_dict = AgentTrafficReferralsResponseTotals.from_dict(agent_traffic_referrals_response_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



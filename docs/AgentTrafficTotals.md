# AgentTrafficTotals


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 
**bytes** | **int** |  | [optional] 
**avg_ttfb_ms** | **int** |  | [optional] 
**verified_requests** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_totals import AgentTrafficTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficTotals from a JSON string
agent_traffic_totals_instance = AgentTrafficTotals.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficTotals.to_json())

# convert the object into a dict
agent_traffic_totals_dict = agent_traffic_totals_instance.to_dict()
# create an instance of AgentTrafficTotals from a dict
agent_traffic_totals_from_dict = AgentTrafficTotals.from_dict(agent_traffic_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



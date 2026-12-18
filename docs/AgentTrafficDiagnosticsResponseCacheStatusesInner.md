# AgentTrafficDiagnosticsResponseCacheStatusesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cache_status** | **str** |  | [optional] 
**requests** | **int** |  | [optional] 
**share_pct** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response_cache_statuses_inner import AgentTrafficDiagnosticsResponseCacheStatusesInner

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponseCacheStatusesInner from a JSON string
agent_traffic_diagnostics_response_cache_statuses_inner_instance = AgentTrafficDiagnosticsResponseCacheStatusesInner.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponseCacheStatusesInner.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_cache_statuses_inner_dict = agent_traffic_diagnostics_response_cache_statuses_inner_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponseCacheStatusesInner from a dict
agent_traffic_diagnostics_response_cache_statuses_inner_from_dict = AgentTrafficDiagnosticsResponseCacheStatusesInner.from_dict(agent_traffic_diagnostics_response_cache_statuses_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



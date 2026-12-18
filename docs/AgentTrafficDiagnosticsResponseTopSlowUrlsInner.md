# AgentTrafficDiagnosticsResponseTopSlowUrlsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | [optional] 
**path** | **str** |  | [optional] 
**requests** | **int** |  | [optional] 
**avg_ttfb_ms** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response_top_slow_urls_inner import AgentTrafficDiagnosticsResponseTopSlowUrlsInner

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponseTopSlowUrlsInner from a JSON string
agent_traffic_diagnostics_response_top_slow_urls_inner_instance = AgentTrafficDiagnosticsResponseTopSlowUrlsInner.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponseTopSlowUrlsInner.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_top_slow_urls_inner_dict = agent_traffic_diagnostics_response_top_slow_urls_inner_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponseTopSlowUrlsInner from a dict
agent_traffic_diagnostics_response_top_slow_urls_inner_from_dict = AgentTrafficDiagnosticsResponseTopSlowUrlsInner.from_dict(agent_traffic_diagnostics_response_top_slow_urls_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



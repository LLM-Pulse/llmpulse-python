# AgentTrafficDiagnosticsResponseContentTypesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | **str** |  | [optional] 
**requests** | **int** |  | [optional] 
**share_pct** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response_content_types_inner import AgentTrafficDiagnosticsResponseContentTypesInner

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponseContentTypesInner from a JSON string
agent_traffic_diagnostics_response_content_types_inner_instance = AgentTrafficDiagnosticsResponseContentTypesInner.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponseContentTypesInner.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_content_types_inner_dict = agent_traffic_diagnostics_response_content_types_inner_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponseContentTypesInner from a dict
agent_traffic_diagnostics_response_content_types_inner_from_dict = AgentTrafficDiagnosticsResponseContentTypesInner.from_dict(agent_traffic_diagnostics_response_content_types_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



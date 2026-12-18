# AgentTrafficDiagnosticsResponseStatusCodesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_code** | **int** |  | [optional] 
**requests** | **int** |  | [optional] 
**share_pct** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response_status_codes_inner import AgentTrafficDiagnosticsResponseStatusCodesInner

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponseStatusCodesInner from a JSON string
agent_traffic_diagnostics_response_status_codes_inner_instance = AgentTrafficDiagnosticsResponseStatusCodesInner.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponseStatusCodesInner.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_status_codes_inner_dict = agent_traffic_diagnostics_response_status_codes_inner_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponseStatusCodesInner from a dict
agent_traffic_diagnostics_response_status_codes_inner_from_dict = AgentTrafficDiagnosticsResponseStatusCodesInner.from_dict(agent_traffic_diagnostics_response_status_codes_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



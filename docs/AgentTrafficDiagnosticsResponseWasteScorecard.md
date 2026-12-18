# AgentTrafficDiagnosticsResponseWasteScorecard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_requests** | **int** |  | [optional] 
**healthy_2xx** | **int** |  | [optional] 
**redirects_3xx** | **int** |  | [optional] 
**client_errors_4xx** | **int** |  | [optional] 
**server_errors_5xx** | **int** |  | [optional] 
**waste_requests** | **int** |  | [optional] 
**waste_pct** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response_waste_scorecard import AgentTrafficDiagnosticsResponseWasteScorecard

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponseWasteScorecard from a JSON string
agent_traffic_diagnostics_response_waste_scorecard_instance = AgentTrafficDiagnosticsResponseWasteScorecard.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponseWasteScorecard.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_waste_scorecard_dict = agent_traffic_diagnostics_response_waste_scorecard_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponseWasteScorecard from a dict
agent_traffic_diagnostics_response_waste_scorecard_from_dict = AgentTrafficDiagnosticsResponseWasteScorecard.from_dict(agent_traffic_diagnostics_response_waste_scorecard_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



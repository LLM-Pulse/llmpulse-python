# AgentTrafficDiagnosticsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**tier** | **str** |  | [optional] 
**clamped** | **bool** |  | [optional] 
**waste_scorecard** | [**AgentTrafficDiagnosticsResponseWasteScorecard**](AgentTrafficDiagnosticsResponseWasteScorecard.md) |  | [optional] 
**status_codes** | [**List[AgentTrafficDiagnosticsResponseStatusCodesInner]**](AgentTrafficDiagnosticsResponseStatusCodesInner.md) |  | [optional] 
**verification_methods** | [**List[AgentTrafficDiagnosticsResponseVerificationMethodsInner]**](AgentTrafficDiagnosticsResponseVerificationMethodsInner.md) |  | [optional] 
**ttfb_distribution** | [**List[AgentTrafficDiagnosticsResponseTtfbDistributionInner]**](AgentTrafficDiagnosticsResponseTtfbDistributionInner.md) |  | [optional] 
**content_types** | [**List[AgentTrafficDiagnosticsResponseContentTypesInner]**](AgentTrafficDiagnosticsResponseContentTypesInner.md) |  | [optional] 
**cache_statuses** | [**List[AgentTrafficDiagnosticsResponseCacheStatusesInner]**](AgentTrafficDiagnosticsResponseCacheStatusesInner.md) |  | [optional] 
**http_methods** | [**List[AgentTrafficDiagnosticsResponseHttpMethodsInner]**](AgentTrafficDiagnosticsResponseHttpMethodsInner.md) |  | [optional] 
**top_slow_urls** | [**List[AgentTrafficDiagnosticsResponseTopSlowUrlsInner]**](AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_diagnostics_response import AgentTrafficDiagnosticsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficDiagnosticsResponse from a JSON string
agent_traffic_diagnostics_response_instance = AgentTrafficDiagnosticsResponse.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficDiagnosticsResponse.to_json())

# convert the object into a dict
agent_traffic_diagnostics_response_dict = agent_traffic_diagnostics_response_instance.to_dict()
# create an instance of AgentTrafficDiagnosticsResponse from a dict
agent_traffic_diagnostics_response_from_dict = AgentTrafficDiagnosticsResponse.from_dict(agent_traffic_diagnostics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentSimulationCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**goal_prompt** | **str** | Task goal for the simulated agent to accomplish on the site (max 1000 characters) | 
**target_url** | **str** | Public HTTP or HTTPS starting URL (defaults to the project website URL) | [optional] 
**agent_profile** | **str** | Model tier and credit cost: fast (1), standard (5), frontier (20) | [optional] 
**access_mode** | **str** | Execution mode: browser (isolated browser sandbox) or fetch (lightweight HTTP) | [optional] 
**mode** | **str** | Branded or non-branded task framing | [optional] 

## Example

```python
from llmpulse.models.agent_simulation_create_request import AgentSimulationCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentSimulationCreateRequest from a JSON string
agent_simulation_create_request_instance = AgentSimulationCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AgentSimulationCreateRequest.to_json())

# convert the object into a dict
agent_simulation_create_request_dict = agent_simulation_create_request_instance.to_dict()
# create an instance of AgentSimulationCreateRequest from a dict
agent_simulation_create_request_from_dict = AgentSimulationCreateRequest.from_dict(agent_simulation_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



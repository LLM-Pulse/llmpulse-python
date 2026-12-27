# AgentSimulationStep


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step** | **int** |  | 
**timestamp** | **datetime** |  | [optional] 
**action** | **str** |  | 
**url** | **str** |  | [optional] 
**page_title** | **str** |  | [optional] 
**http_status** | **int** |  | [optional] 
**reasoning** | **str** |  | [optional] 
**blocker** | **str** |  | [optional] 
**console_errors_count** | **int** |  | 
**duration_ms** | **int** |  | [optional] 
**has_screenshot** | **bool** |  | 

## Example

```python
from llmpulse.models.agent_simulation_step import AgentSimulationStep

# TODO update the JSON string below
json = "{}"
# create an instance of AgentSimulationStep from a JSON string
agent_simulation_step_instance = AgentSimulationStep.from_json(json)
# print the JSON string representation of the object
print(AgentSimulationStep.to_json())

# convert the object into a dict
agent_simulation_step_dict = agent_simulation_step_instance.to_dict()
# create an instance of AgentSimulationStep from a dict
agent_simulation_step_from_dict = AgentSimulationStep.from_dict(agent_simulation_step_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentSimulationRunList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**page** | **int** |  | 
**per_page** | **int** |  | 
**total** | **int** |  | 
**data** | [**List[AgentSimulationRun]**](AgentSimulationRun.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_simulation_run_list import AgentSimulationRunList

# TODO update the JSON string below
json = "{}"
# create an instance of AgentSimulationRunList from a JSON string
agent_simulation_run_list_instance = AgentSimulationRunList.from_json(json)
# print the JSON string representation of the object
print(AgentSimulationRunList.to_json())

# convert the object into a dict
agent_simulation_run_list_dict = agent_simulation_run_list_instance.to_dict()
# create an instance of AgentSimulationRunList from a dict
agent_simulation_run_list_from_dict = AgentSimulationRunList.from_dict(agent_simulation_run_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



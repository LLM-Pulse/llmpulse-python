# AgentSimulationRun


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**agent_profile** | **str** |  | 
**model** | **str** |  | 
**access_mode** | **str** |  | 
**mode** | **str** |  | 
**trigger** | **str** |  | 
**goal_prompt** | **str** |  | 
**target_url** | **str** |  | 
**status** | **str** |  | 
**outcome** | **str** |  | [optional] 
**blocker_category** | **str** |  | [optional] 
**credits_charged** | **int** |  | 
**credits_refunded** | **bool** |  | 
**steps_count** | **int** |  | 
**duration_ms** | **int** |  | [optional] 
**summary** | **str** |  | [optional] 
**winner_brand** | **str** |  | [optional] 
**started_at** | **datetime** |  | [optional] 
**completed_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**app_url** | **str** |  | 

## Example

```python
from llmpulse.models.agent_simulation_run import AgentSimulationRun

# TODO update the JSON string below
json = "{}"
# create an instance of AgentSimulationRun from a JSON string
agent_simulation_run_instance = AgentSimulationRun.from_json(json)
# print the JSON string representation of the object
print(AgentSimulationRun.to_json())

# convert the object into a dict
agent_simulation_run_dict = agent_simulation_run_instance.to_dict()
# create an instance of AgentSimulationRun from a dict
agent_simulation_run_from_dict = AgentSimulationRun.from_dict(agent_simulation_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentReadinessCheck


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**level** | **int** |  | 
**category** | **str** |  | 
**severity** | **str** |  | 
**status** | **str** |  | 
**title** | **str** |  | [optional] 
**detail** | **str** |  | [optional] 
**failing_pages** | **List[str]** |  | 

## Example

```python
from llmpulse.models.agent_readiness_check import AgentReadinessCheck

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessCheck from a JSON string
agent_readiness_check_instance = AgentReadinessCheck.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessCheck.to_json())

# convert the object into a dict
agent_readiness_check_dict = agent_readiness_check_instance.to_dict()
# create an instance of AgentReadinessCheck from a dict
agent_readiness_check_from_dict = AgentReadinessCheck.from_dict(agent_readiness_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



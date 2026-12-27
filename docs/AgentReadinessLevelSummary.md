# AgentReadinessLevelSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **int** |  | 
**key** | **str** |  | 
**score** | **int** |  | 
**passed** | **int** |  | 
**warnings** | **int** |  | 
**failed** | **int** |  | 
**informational** | **int** |  | 
**total** | **int** |  | 
**unlocked** | **bool** |  | 

## Example

```python
from llmpulse.models.agent_readiness_level_summary import AgentReadinessLevelSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessLevelSummary from a JSON string
agent_readiness_level_summary_instance = AgentReadinessLevelSummary.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessLevelSummary.to_json())

# convert the object into a dict
agent_readiness_level_summary_dict = agent_readiness_level_summary_instance.to_dict()
# create an instance of AgentReadinessLevelSummary from a dict
agent_readiness_level_summary_from_dict = AgentReadinessLevelSummary.from_dict(agent_readiness_level_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



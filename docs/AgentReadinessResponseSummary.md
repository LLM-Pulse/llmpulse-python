# AgentReadinessResponseSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **int** |  | 
**warnings** | **int** |  | 
**failed** | **int** |  | 
**informational** | **int** |  | 
**total** | **int** |  | 

## Example

```python
from llmpulse.models.agent_readiness_response_summary import AgentReadinessResponseSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessResponseSummary from a JSON string
agent_readiness_response_summary_instance = AgentReadinessResponseSummary.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessResponseSummary.to_json())

# convert the object into a dict
agent_readiness_response_summary_dict = agent_readiness_response_summary_instance.to_dict()
# create an instance of AgentReadinessResponseSummary from a dict
agent_readiness_response_summary_from_dict = AgentReadinessResponseSummary.from_dict(agent_readiness_response_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



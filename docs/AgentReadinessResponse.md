# AgentReadinessResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**scan_id** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**status** | **str** |  | 
**trigger** | **str** |  | [optional] 
**level** | **int** |  | [optional] 
**level_key** | **str** |  | [optional] 
**next_level** | **int** |  | [optional] 
**next_level_key** | **str** |  | [optional] 
**overall_score** | **int** |  | [optional] 
**grade** | **str** |  | [optional] 
**blocking_check_ids** | **List[str]** |  | 
**pages_count** | **int** |  | 
**failing_pages_count** | **int** |  | 
**summary** | [**AgentReadinessResponseSummary**](AgentReadinessResponseSummary.md) |  | 
**levels** | [**List[AgentReadinessLevelSummary]**](AgentReadinessLevelSummary.md) |  | 
**edge_mismatches_count** | **int** |  | 
**checks** | [**List[AgentReadinessCheck]**](AgentReadinessCheck.md) |  | 
**completed_at** | **datetime** |  | [optional] 
**app_url** | **str** |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_readiness_response import AgentReadinessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessResponse from a JSON string
agent_readiness_response_instance = AgentReadinessResponse.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessResponse.to_json())

# convert the object into a dict
agent_readiness_response_dict = agent_readiness_response_instance.to_dict()
# create an instance of AgentReadinessResponse from a dict
agent_readiness_response_from_dict = AgentReadinessResponse.from_dict(agent_readiness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



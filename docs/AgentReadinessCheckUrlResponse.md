# AgentReadinessCheckUrlResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**id** | **str** |  | 
**url** | **str** |  | 
**source** | **str** |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 
**app_url** | **str** |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_readiness_check_url_response import AgentReadinessCheckUrlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessCheckUrlResponse from a JSON string
agent_readiness_check_url_response_instance = AgentReadinessCheckUrlResponse.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessCheckUrlResponse.to_json())

# convert the object into a dict
agent_readiness_check_url_response_dict = agent_readiness_check_url_response_instance.to_dict()
# create an instance of AgentReadinessCheckUrlResponse from a dict
agent_readiness_check_url_response_from_dict = AgentReadinessCheckUrlResponse.from_dict(agent_readiness_check_url_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



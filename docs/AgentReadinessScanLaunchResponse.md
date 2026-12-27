# AgentReadinessScanLaunchResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**scan_id** | **str** |  | 
**domain** | **str** |  | 
**status** | **str** |  | 
**trigger** | **str** |  | 
**created_at** | **datetime** |  | 
**app_url** | **str** |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_readiness_scan_launch_response import AgentReadinessScanLaunchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessScanLaunchResponse from a JSON string
agent_readiness_scan_launch_response_instance = AgentReadinessScanLaunchResponse.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessScanLaunchResponse.to_json())

# convert the object into a dict
agent_readiness_scan_launch_response_dict = agent_readiness_scan_launch_response_instance.to_dict()
# create an instance of AgentReadinessScanLaunchResponse from a dict
agent_readiness_scan_launch_response_from_dict = AgentReadinessScanLaunchResponse.from_dict(agent_readiness_scan_launch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentReadinessScanLaunchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 

## Example

```python
from llmpulse.models.agent_readiness_scan_launch_request import AgentReadinessScanLaunchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessScanLaunchRequest from a JSON string
agent_readiness_scan_launch_request_instance = AgentReadinessScanLaunchRequest.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessScanLaunchRequest.to_json())

# convert the object into a dict
agent_readiness_scan_launch_request_dict = agent_readiness_scan_launch_request_instance.to_dict()
# create an instance of AgentReadinessScanLaunchRequest from a dict
agent_readiness_scan_launch_request_from_dict = AgentReadinessScanLaunchRequest.from_dict(agent_readiness_scan_launch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



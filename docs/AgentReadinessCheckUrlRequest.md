# AgentReadinessCheckUrlRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**url** | **str** | Public HTTP or HTTPS URL to check | 

## Example

```python
from llmpulse.models.agent_readiness_check_url_request import AgentReadinessCheckUrlRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessCheckUrlRequest from a JSON string
agent_readiness_check_url_request_instance = AgentReadinessCheckUrlRequest.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessCheckUrlRequest.to_json())

# convert the object into a dict
agent_readiness_check_url_request_dict = agent_readiness_check_url_request_instance.to_dict()
# create an instance of AgentReadinessCheckUrlRequest from a dict
agent_readiness_check_url_request_from_dict = AgentReadinessCheckUrlRequest.from_dict(agent_readiness_check_url_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



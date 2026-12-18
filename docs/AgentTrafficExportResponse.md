# AgentTrafficExportResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**export_id** | **str** |  | [optional] 
**project_id** | **int** |  | [optional] 
**dataset** | **str** |  | [optional] 
**format** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**rows_exported** | **int** |  | [optional] 
**file_bytes** | **int** |  | [optional] 
**download_url** | **str** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 
**error_message** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_export_response import AgentTrafficExportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficExportResponse from a JSON string
agent_traffic_export_response_instance = AgentTrafficExportResponse.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficExportResponse.to_json())

# convert the object into a dict
agent_traffic_export_response_dict = agent_traffic_export_response_instance.to_dict()
# create an instance of AgentTrafficExportResponse from a dict
agent_traffic_export_response_from_dict = AgentTrafficExportResponse.from_dict(agent_traffic_export_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



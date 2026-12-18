# AgentTrafficExportCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**dataset** | **str** |  | [optional] [default to 'per_url']
**file_format** | **str** |  | [optional] [default to 'csv.gz']
**range** | **int** |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**bot** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**bot_category** | **str** |  | [optional] 
**host** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**verified_only** | **bool** |  | [optional] [default to False]
**active_pages_only** | **bool** |  | [optional] [default to False]
**path** | **str** |  | [optional] 
**path_match** | **str** |  | [optional] [default to 'contains']
**dimension** | **str** |  | [optional] 
**segment** | **str** |  | [optional] 
**inline** | **bool** |  | [optional] [default to False]

## Example

```python
from llmpulse.models.agent_traffic_export_create_request import AgentTrafficExportCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficExportCreateRequest from a JSON string
agent_traffic_export_create_request_instance = AgentTrafficExportCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficExportCreateRequest.to_json())

# convert the object into a dict
agent_traffic_export_create_request_dict = agent_traffic_export_create_request_instance.to_dict()
# create an instance of AgentTrafficExportCreateRequest from a dict
agent_traffic_export_create_request_from_dict = AgentTrafficExportCreateRequest.from_dict(agent_traffic_export_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# IntelligenceTaskRegenerateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**user_instructions** | **str** | Replaces the instructions of the task | [optional] 
**existing_content** | **str** | For an update task: replaces the content to rewrite | [optional] 
**existing_content_url** | **str** | For an update task: replaces the URL to rewrite | [optional] 

## Example

```python
from llmpulse.models.intelligence_task_regenerate_request import IntelligenceTaskRegenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceTaskRegenerateRequest from a JSON string
intelligence_task_regenerate_request_instance = IntelligenceTaskRegenerateRequest.from_json(json)
# print the JSON string representation of the object
print(IntelligenceTaskRegenerateRequest.to_json())

# convert the object into a dict
intelligence_task_regenerate_request_dict = intelligence_task_regenerate_request_instance.to_dict()
# create an instance of IntelligenceTaskRegenerateRequest from a dict
intelligence_task_regenerate_request_from_dict = IntelligenceTaskRegenerateRequest.from_dict(intelligence_task_regenerate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



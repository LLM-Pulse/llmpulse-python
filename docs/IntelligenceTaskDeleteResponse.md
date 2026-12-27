# IntelligenceTaskDeleteResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**deleted** | **bool** | Always true | 
**id** | **int** |  | 
**title** | **str** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.intelligence_task_delete_response import IntelligenceTaskDeleteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceTaskDeleteResponse from a JSON string
intelligence_task_delete_response_instance = IntelligenceTaskDeleteResponse.from_json(json)
# print the JSON string representation of the object
print(IntelligenceTaskDeleteResponse.to_json())

# convert the object into a dict
intelligence_task_delete_response_dict = intelligence_task_delete_response_instance.to_dict()
# create an instance of IntelligenceTaskDeleteResponse from a dict
intelligence_task_delete_response_from_dict = IntelligenceTaskDeleteResponse.from_dict(intelligence_task_delete_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



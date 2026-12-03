# LocationDeleteResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**deleted** | **bool** |  | 
**id** | **int** |  | 
**label** | **str** |  | 
**deleted_prompts_count** | **int** | Number of prompts deleted alongside the location (0 unless delete_prompts&#x3D;true) | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.location_delete_response import LocationDeleteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationDeleteResponse from a JSON string
location_delete_response_instance = LocationDeleteResponse.from_json(json)
# print the JSON string representation of the object
print(LocationDeleteResponse.to_json())

# convert the object into a dict
location_delete_response_dict = location_delete_response_instance.to_dict()
# create an instance of LocationDeleteResponse from a dict
location_delete_response_from_dict = LocationDeleteResponse.from_dict(location_delete_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



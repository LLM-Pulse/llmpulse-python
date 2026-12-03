# LocationUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**label** | **str** | New display label unique within the project (only label can be updated) | 

## Example

```python
from llmpulse.models.location_update_request import LocationUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LocationUpdateRequest from a JSON string
location_update_request_instance = LocationUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(LocationUpdateRequest.to_json())

# convert the object into a dict
location_update_request_dict = location_update_request_instance.to_dict()
# create an instance of LocationUpdateRequest from a dict
location_update_request_from_dict = LocationUpdateRequest.from_dict(location_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



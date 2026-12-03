# LocationsListResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**locations** | [**List[TrackingLocationListItem]**](TrackingLocationListItem.md) |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.locations_list_response import LocationsListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationsListResponse from a JSON string
locations_list_response_instance = LocationsListResponse.from_json(json)
# print the JSON string representation of the object
print(LocationsListResponse.to_json())

# convert the object into a dict
locations_list_response_dict = locations_list_response_instance.to_dict()
# create an instance of LocationsListResponse from a dict
locations_list_response_from_dict = LocationsListResponse.from_dict(locations_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



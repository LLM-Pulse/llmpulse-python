# LocationLookupResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**query** | **str** |  | 
**candidates** | [**List[TrackingLocationCandidate]**](TrackingLocationCandidate.md) |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.location_lookup_response import LocationLookupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationLookupResponse from a JSON string
location_lookup_response_instance = LocationLookupResponse.from_json(json)
# print the JSON string representation of the object
print(LocationLookupResponse.to_json())

# convert the object into a dict
location_lookup_response_dict = location_lookup_response_instance.to_dict()
# create an instance of LocationLookupResponse from a dict
location_lookup_response_from_dict = LocationLookupResponse.from_dict(location_lookup_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



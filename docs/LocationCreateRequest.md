# LocationCreateRequest

Save a city as a tracking location, either from a city name query or from explicit coordinates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**query** | **str** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional] 
**label** | **str** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional] 
**kind** | **str** | Location precision. Only city (~10 km) can be created; defaults to city | [optional] 
**latitude** | **float** | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional] 
**longitude** | **float** | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional] 
**country_code** | **str** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional] 
**region** | **str** | Optional state, province or region name | [optional] 
**city** | **str** | Optional city name | [optional] 
**district** | **str** | Optional district or neighborhood name (not stored for a city) | [optional] 
**postal_code** | **str** | Optional postal code (not stored for a city) | [optional] 
**timezone** | **str** | Optional IANA timezone identifier (e.g. America/New_York) | [optional] 

## Example

```python
from llmpulse.models.location_create_request import LocationCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LocationCreateRequest from a JSON string
location_create_request_instance = LocationCreateRequest.from_json(json)
# print the JSON string representation of the object
print(LocationCreateRequest.to_json())

# convert the object into a dict
location_create_request_dict = location_create_request_instance.to_dict()
# create an instance of LocationCreateRequest from a dict
location_create_request_from_dict = LocationCreateRequest.from_dict(location_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



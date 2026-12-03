# TrackingLocationListItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**label** | **str** | Display label unique within the project | 
**kind** | **str** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) | 
**latitude** | **float** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places | 
**longitude** | **float** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places | 
**radius_m** | **int** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) | 
**country_code** | **str** | ISO 3166-1 alpha-2 country code | 
**region** | **str** | State, province or region name | 
**city** | **str** | City name | 
**district** | **str** | District or neighborhood name | 
**postal_code** | **str** | Postal code | 
**timezone** | **str** | IANA timezone identifier (e.g. Europe/Madrid) | 
**prompts_count** | **int** | Active prompts attached to this location | 

## Example

```python
from llmpulse.models.tracking_location_list_item import TrackingLocationListItem

# TODO update the JSON string below
json = "{}"
# create an instance of TrackingLocationListItem from a JSON string
tracking_location_list_item_instance = TrackingLocationListItem.from_json(json)
# print the JSON string representation of the object
print(TrackingLocationListItem.to_json())

# convert the object into a dict
tracking_location_list_item_dict = tracking_location_list_item_instance.to_dict()
# create an instance of TrackingLocationListItem from a dict
tracking_location_list_item_from_dict = TrackingLocationListItem.from_dict(tracking_location_list_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



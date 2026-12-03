# LocationMetricsLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**label** | **str** |  | [optional] 
**kind** | **str** |  | [optional] 
**country_code** | **str** |  | [optional] 
**latitude** | **float** |  | [optional] 
**longitude** | **float** |  | [optional] 
**radius_m** | **int** |  | [optional] 
**place_line** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_location import LocationMetricsLocation

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsLocation from a JSON string
location_metrics_location_instance = LocationMetricsLocation.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsLocation.to_json())

# convert the object into a dict
location_metrics_location_dict = location_metrics_location_instance.to_dict()
# create an instance of LocationMetricsLocation from a dict
location_metrics_location_from_dict = LocationMetricsLocation.from_dict(location_metrics_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# LocationMetricsKpis


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**locations_tracked** | **int** |  | [optional] 
**country_baseline** | **float** |  | [optional] 
**strongest** | [**LocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] 
**weakest** | [**LocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] 
**leading_count** | **int** |  | [optional] 
**leading_total** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_kpis import LocationMetricsKpis

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsKpis from a JSON string
location_metrics_kpis_instance = LocationMetricsKpis.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsKpis.to_json())

# convert the object into a dict
location_metrics_kpis_dict = location_metrics_kpis_instance.to_dict()
# create an instance of LocationMetricsKpis from a dict
location_metrics_kpis_from_dict = LocationMetricsKpis.from_dict(location_metrics_kpis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



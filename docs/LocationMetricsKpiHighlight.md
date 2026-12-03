# LocationMetricsKpiHighlight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**label** | **str** |  | [optional] 
**mention_rate** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_kpi_highlight import LocationMetricsKpiHighlight

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsKpiHighlight from a JSON string
location_metrics_kpi_highlight_instance = LocationMetricsKpiHighlight.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsKpiHighlight.to_json())

# convert the object into a dict
location_metrics_kpi_highlight_dict = location_metrics_kpi_highlight_instance.to_dict()
# create an instance of LocationMetricsKpiHighlight from a dict
location_metrics_kpi_highlight_from_dict = LocationMetricsKpiHighlight.from_dict(location_metrics_kpi_highlight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# LocationMetricsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_from** | **datetime** |  | [optional] 
**to** | **datetime** |  | [optional] 
**filters** | [**MetricsFiltersEcho**](MetricsFiltersEcho.md) |  | [optional] 
**kpis** | [**LocationMetricsKpis**](LocationMetricsKpis.md) |  | [optional] 
**data** | [**List[LocationMetricsItem]**](LocationMetricsItem.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_response import LocationMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsResponse from a JSON string
location_metrics_response_instance = LocationMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsResponse.to_json())

# convert the object into a dict
location_metrics_response_dict = location_metrics_response_instance.to_dict()
# create an instance of LocationMetricsResponse from a dict
location_metrics_response_from_dict = LocationMetricsResponse.from_dict(location_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



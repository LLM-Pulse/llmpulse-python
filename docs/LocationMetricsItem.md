# LocationMetricsItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**location** | [**LocationMetricsLocation**](LocationMetricsLocation.md) |  | [optional] 
**answers** | **int** |  | [optional] 
**mentions** | **int** |  | [optional] 
**mention_rate** | **float** |  | [optional] 
**country_baseline_mention_rate** | **float** |  | [optional] 
**delta_vs_country_pp** | **float** |  | [optional] 
**ai_visibility_score** | **float** |  | [optional] 
**avg_position** | **float** |  | [optional] 
**leader** | [**LocationMetricsLeader**](LocationMetricsLeader.md) |  | [optional] 
**models_asked** | **List[str]** |  | [optional] 
**models_enabled_count** | **int** |  | [optional] 
**by_model** | [**List[LocationMetricsByModel]**](LocationMetricsByModel.md) |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_item import LocationMetricsItem

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsItem from a JSON string
location_metrics_item_instance = LocationMetricsItem.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsItem.to_json())

# convert the object into a dict
location_metrics_item_dict = location_metrics_item_instance.to_dict()
# create an instance of LocationMetricsItem from a dict
location_metrics_item_from_dict = LocationMetricsItem.from_dict(location_metrics_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



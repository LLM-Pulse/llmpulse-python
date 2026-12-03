# LocationMetricsByModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** |  | [optional] 
**supported** | **bool** |  | [optional] 
**answers** | **int** |  | [optional] 
**mentions** | **int** |  | [optional] 
**mention_rate** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_by_model import LocationMetricsByModel

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsByModel from a JSON string
location_metrics_by_model_instance = LocationMetricsByModel.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsByModel.to_json())

# convert the object into a dict
location_metrics_by_model_dict = location_metrics_by_model_instance.to_dict()
# create an instance of LocationMetricsByModel from a dict
location_metrics_by_model_from_dict = LocationMetricsByModel.from_dict(location_metrics_by_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



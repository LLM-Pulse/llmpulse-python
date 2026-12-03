# LocationMetricsLeader


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**mention_rate** | **float** |  | [optional] 
**is_brand** | **bool** |  | [optional] 

## Example

```python
from llmpulse.models.location_metrics_leader import LocationMetricsLeader

# TODO update the JSON string below
json = "{}"
# create an instance of LocationMetricsLeader from a JSON string
location_metrics_leader_instance = LocationMetricsLeader.from_json(json)
# print the JSON string representation of the object
print(LocationMetricsLeader.to_json())

# convert the object into a dict
location_metrics_leader_dict = location_metrics_leader_instance.to_dict()
# create an instance of LocationMetricsLeader from a dict
location_metrics_leader_from_dict = LocationMetricsLeader.from_dict(location_metrics_leader_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



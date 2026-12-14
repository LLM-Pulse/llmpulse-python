# AgentTrafficSegmentsDimension


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**version** | **int** |  | [optional] 
**rule_count** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_segments_dimension import AgentTrafficSegmentsDimension

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficSegmentsDimension from a JSON string
agent_traffic_segments_dimension_instance = AgentTrafficSegmentsDimension.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficSegmentsDimension.to_json())

# convert the object into a dict
agent_traffic_segments_dimension_dict = agent_traffic_segments_dimension_instance.to_dict()
# create an instance of AgentTrafficSegmentsDimension from a dict
agent_traffic_segments_dimension_from_dict = AgentTrafficSegmentsDimension.from_dict(agent_traffic_segments_dimension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



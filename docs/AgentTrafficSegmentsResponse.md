# AgentTrafficSegmentsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**tier** | **str** |  | [optional] 
**clamped** | **bool** |  | [optional] 
**dimension** | [**AgentTrafficSegmentsDimension**](AgentTrafficSegmentsDimension.md) |  | [optional] 
**totals** | [**AgentTrafficTotals**](AgentTrafficTotals.md) |  | [optional] 
**unique_url_count** | **int** |  | [optional] 
**data** | [**List[AgentTrafficSegmentSummary]**](AgentTrafficSegmentSummary.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_segments_response import AgentTrafficSegmentsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficSegmentsResponse from a JSON string
agent_traffic_segments_response_instance = AgentTrafficSegmentsResponse.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficSegmentsResponse.to_json())

# convert the object into a dict
agent_traffic_segments_response_dict = agent_traffic_segments_response_instance.to_dict()
# create an instance of AgentTrafficSegmentsResponse from a dict
agent_traffic_segments_response_from_dict = AgentTrafficSegmentsResponse.from_dict(agent_traffic_segments_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentTrafficSegmentSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**color** | **str** |  | [optional] 
**is_other** | **bool** |  | [optional] 
**requests** | **int** |  | [optional] 
**unique_urls** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 
**bytes** | **int** |  | [optional] 
**avg_ttfb_ms** | **int** |  | [optional] 
**share_pct** | **float** |  | [optional] 
**url_share_pct** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_segment_summary import AgentTrafficSegmentSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficSegmentSummary from a JSON string
agent_traffic_segment_summary_instance = AgentTrafficSegmentSummary.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficSegmentSummary.to_json())

# convert the object into a dict
agent_traffic_segment_summary_dict = agent_traffic_segment_summary_instance.to_dict()
# create an instance of AgentTrafficSegmentSummary from a dict
agent_traffic_segment_summary_from_dict = AgentTrafficSegmentSummary.from_dict(agent_traffic_segment_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



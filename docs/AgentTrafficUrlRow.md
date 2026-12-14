# AgentTrafficUrlRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | [optional] 
**path** | **str** |  | [optional] 
**day** | **date** |  | [optional] 
**segment** | **str** |  | [optional] 
**segment_name** | **str** |  | [optional] 
**requests** | **int** |  | [optional] 
**bytes** | **int** |  | [optional] 
**status_2xx** | **int** |  | [optional] 
**status_3xx** | **int** |  | [optional] 
**status_4xx** | **int** |  | [optional] 
**status_5xx** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 
**first_seen** | **date** |  | [optional] 
**last_seen** | **date** |  | [optional] 
**avg_ttfb_ms** | **int** |  | [optional] 
**verified_requests** | **int** |  | [optional] 
**active_page** | **bool** |  | [optional] 
**bots** | [**List[AgentTrafficUrlBotCount]**](AgentTrafficUrlBotCount.md) |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_url_row import AgentTrafficUrlRow

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficUrlRow from a JSON string
agent_traffic_url_row_instance = AgentTrafficUrlRow.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficUrlRow.to_json())

# convert the object into a dict
agent_traffic_url_row_dict = agent_traffic_url_row_instance.to_dict()
# create an instance of AgentTrafficUrlRow from a dict
agent_traffic_url_row_from_dict = AgentTrafficUrlRow.from_dict(agent_traffic_url_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



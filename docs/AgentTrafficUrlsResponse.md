# AgentTrafficUrlsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_from** | **date** |  | [optional] 
**to** | **date** |  | [optional] 
**view** | **str** |  | [optional] 
**tier** | **str** |  | [optional] 
**clamped** | **bool** |  | [optional] 
**dimension** | **str** |  | [optional] 
**segment** | **str** |  | [optional] 
**sort** | **str** |  | [optional] 
**sort_dir** | **str** |  | [optional] 
**page** | **int** |  | [optional] 
**per_page** | **int** |  | [optional] 
**total** | **int** |  | [optional] 
**unique_url_count** | **int** |  | [optional] 
**totals** | [**AgentTrafficTotals**](AgentTrafficTotals.md) |  | [optional] 
**facets** | [**AgentTrafficUrlsFacets**](AgentTrafficUrlsFacets.md) |  | [optional] 
**data** | [**List[AgentTrafficUrlRow]**](AgentTrafficUrlRow.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_urls_response import AgentTrafficUrlsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficUrlsResponse from a JSON string
agent_traffic_urls_response_instance = AgentTrafficUrlsResponse.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficUrlsResponse.to_json())

# convert the object into a dict
agent_traffic_urls_response_dict = agent_traffic_urls_response_instance.to_dict()
# create an instance of AgentTrafficUrlsResponse from a dict
agent_traffic_urls_response_from_dict = AgentTrafficUrlsResponse.from_dict(agent_traffic_urls_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



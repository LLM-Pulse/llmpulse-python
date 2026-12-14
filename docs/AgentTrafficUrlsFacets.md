# AgentTrafficUrlsFacets


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hosts** | **List[str]** |  | [optional] 
**companies** | **List[str]** |  | [optional] 
**bots** | **List[str]** |  | [optional] 

## Example

```python
from llmpulse.models.agent_traffic_urls_facets import AgentTrafficUrlsFacets

# TODO update the JSON string below
json = "{}"
# create an instance of AgentTrafficUrlsFacets from a JSON string
agent_traffic_urls_facets_instance = AgentTrafficUrlsFacets.from_json(json)
# print the JSON string representation of the object
print(AgentTrafficUrlsFacets.to_json())

# convert the object into a dict
agent_traffic_urls_facets_dict = agent_traffic_urls_facets_instance.to_dict()
# create an instance of AgentTrafficUrlsFacets from a dict
agent_traffic_urls_facets_from_dict = AgentTrafficUrlsFacets.from_dict(agent_traffic_urls_facets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



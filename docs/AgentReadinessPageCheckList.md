# AgentReadinessPageCheckList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**page** | **int** |  | 
**per_page** | **int** |  | 
**total** | **int** |  | 
**data** | [**List[AgentReadinessPageCheck]**](AgentReadinessPageCheck.md) |  | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.agent_readiness_page_check_list import AgentReadinessPageCheckList

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessPageCheckList from a JSON string
agent_readiness_page_check_list_instance = AgentReadinessPageCheckList.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessPageCheckList.to_json())

# convert the object into a dict
agent_readiness_page_check_list_dict = agent_readiness_page_check_list_instance.to_dict()
# create an instance of AgentReadinessPageCheckList from a dict
agent_readiness_page_check_list_from_dict = AgentReadinessPageCheckList.from_dict(agent_readiness_page_check_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AgentReadinessPageCheck


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**url** | **str** |  | 
**source** | **str** |  | 
**status** | **str** |  | 
**http_status** | **int** |  | [optional] 
**ttfb_ms** | **int** |  | [optional] 
**js_rendered** | **bool** |  | 
**failing_check_ids** | **List[str]** |  | 
**failing_checks_count** | **int** |  | 
**completed_at** | **datetime** |  | [optional] 
**app_url** | **str** |  | 

## Example

```python
from llmpulse.models.agent_readiness_page_check import AgentReadinessPageCheck

# TODO update the JSON string below
json = "{}"
# create an instance of AgentReadinessPageCheck from a JSON string
agent_readiness_page_check_instance = AgentReadinessPageCheck.from_json(json)
# print the JSON string representation of the object
print(AgentReadinessPageCheck.to_json())

# convert the object into a dict
agent_readiness_page_check_dict = agent_readiness_page_check_instance.to_dict()
# create an instance of AgentReadinessPageCheck from a dict
agent_readiness_page_check_from_dict = AgentReadinessPageCheck.from_dict(agent_readiness_page_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



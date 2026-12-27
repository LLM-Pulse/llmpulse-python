# IntelligenceTaskUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**title** | **str** | New name of the task. The heading of its text stays as it is | [optional] 
**archived** | **bool** | true archives the task, false brings an archived one back | [optional] 
**published_url** | **str** | Address of the page the text was published as, on any site. From then on page_citations in GET /intelligence_tasks/{id} counts the AI answers citing it. Empty stops counting | [optional] 
**published_on** | **date** | Day that page was published, not in the future. Today for a new address sent without it | [optional] 
**edits** | **Dict[str, str]** | Dotted result_data paths (title, sections.0.content, key_points.2) mapped to their replacement text. Only string fields that already exist are editable; sections cannot be added or removed. | [optional] 
**result_version** | **str** | Optional. The result_version of the task as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) and nothing is written if the task was regenerated since. Omitted, null or empty, the edits apply to whatever the task holds now | [optional] 

## Example

```python
from llmpulse.models.intelligence_task_update_request import IntelligenceTaskUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceTaskUpdateRequest from a JSON string
intelligence_task_update_request_instance = IntelligenceTaskUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(IntelligenceTaskUpdateRequest.to_json())

# convert the object into a dict
intelligence_task_update_request_dict = intelligence_task_update_request_instance.to_dict()
# create an instance of IntelligenceTaskUpdateRequest from a dict
intelligence_task_update_request_from_dict = IntelligenceTaskUpdateRequest.from_dict(intelligence_task_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



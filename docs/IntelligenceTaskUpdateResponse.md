# IntelligenceTaskUpdateResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**public_id** | **str** |  | [optional] 
**project_id** | **int** |  | [optional] 
**task_type** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**prompt_id** | **int** |  | [optional] 
**prompt_text** | **str** |  | [optional] 
**agentic_mode** | **bool** |  | [optional] 
**custom_topic** | **str** |  | [optional] 
**user_instructions** | **str** |  | [optional] 
**output_language_code** | **str** |  | [optional] 
**word_count** | **int** |  | [optional] 
**result_data** | **object** | The content as the AI wrote it, once status is completed; null before that. Edits of the document live in document, not here. A product_listing task returns title, summary, description_html (p, ul, ol, li, strong, em, h3 and br only), faq (question and answer pairs), seo_title, seo_description, image_alts (image_id and alt), changes (field and reason) and labels | [optional] 
**document** | [**IntelligenceTaskDocument**](IntelligenceTaskDocument.md) |  | [optional] 
**error_message** | **str** |  | [optional] 
**estimated_time** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**processed_at** | **datetime** |  | [optional] 
**archived_at** | **datetime** | When the task was archived; null unless it is | [optional] 
**published_url** | **str** | Address of the page the text was published as, once someone says it; null until then | [optional] 
**published_on** | **date** | Day that page was published | [optional] 
**manually_edited_at** | **datetime** | When the content was last edited by hand; null while the output is as generated | [optional] 
**edited_by_user_id** | **int** | User behind the last manual edit; null for an unedited task or an edit made from an embedded portal | [optional] 
**result_version** | **str** | Concurrency token for content edits: send it back as result_version on PATCH /intelligence_tasks/{id} so an edit composed before a regeneration is refused with ERR_STALE_CONTENT (409). It is \&quot;0\&quot; until the task first completes, then changes each time a generation or regeneration replaces result_data, never on a manual edit or a revert. Treat it as opaque text | [optional] 
**cms_drafts** | [**List[CmsPublication]**](CmsPublication.md) | Drafts sent from this task to the connected WordPress site, newest first (up to 10). Only GET /intelligence_tasks/{id} returns it, and never on a white-label portal host | [optional] 
**request_id** | **str** |  | [optional] 
**changed_paths** | **List[str]** | Paths whose text actually changed; empty when every value matched the stored text | [optional] 

## Example

```python
from llmpulse.models.intelligence_task_update_response import IntelligenceTaskUpdateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligenceTaskUpdateResponse from a JSON string
intelligence_task_update_response_instance = IntelligenceTaskUpdateResponse.from_json(json)
# print the JSON string representation of the object
print(IntelligenceTaskUpdateResponse.to_json())

# convert the object into a dict
intelligence_task_update_response_dict = intelligence_task_update_response_instance.to_dict()
# create an instance of IntelligenceTaskUpdateResponse from a dict
intelligence_task_update_response_from_dict = IntelligenceTaskUpdateResponse.from_dict(intelligence_task_update_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



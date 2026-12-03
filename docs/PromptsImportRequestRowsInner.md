# PromptsImportRequestRowsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **str** | The prompt text, up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A longer new prompt skips the row, which comes back in row_errors; a row matching a prompt the project already tracks counts as a duplicate | 
**country_code** | **str** | ISO 3166-1 alpha-2 code or country name (default the project country) | [optional] 
**language_code** | **str** | ISO language code or language name (default the project language) | [optional] 
**location_id** | **int** | Optional saved tracking location ID in this project (must match the row&#39;s country_code). Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE. | [optional] 
**tags** | **List[str]** | Tag names for this prompt, created when missing | [optional] 

## Example

```python
from llmpulse.models.prompts_import_request_rows_inner import PromptsImportRequestRowsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PromptsImportRequestRowsInner from a JSON string
prompts_import_request_rows_inner_instance = PromptsImportRequestRowsInner.from_json(json)
# print the JSON string representation of the object
print(PromptsImportRequestRowsInner.to_json())

# convert the object into a dict
prompts_import_request_rows_inner_dict = prompts_import_request_rows_inner_instance.to_dict()
# create an instance of PromptsImportRequestRowsInner from a dict
prompts_import_request_rows_inner_from_dict = PromptsImportRequestRowsInner.from_dict(prompts_import_request_rows_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



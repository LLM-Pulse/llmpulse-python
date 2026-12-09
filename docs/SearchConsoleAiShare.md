# SearchConsoleAiShare


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions_pct** | **float** | Percentage (0-100) of overall impressions from generative AI features | [optional] 
**clicks_pct** | **float** | Percentage (0-100) of overall clicks from generative AI features | [optional] 

## Example

```python
from llmpulse.models.search_console_ai_share import SearchConsoleAiShare

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleAiShare from a JSON string
search_console_ai_share_instance = SearchConsoleAiShare.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleAiShare.to_json())

# convert the object into a dict
search_console_ai_share_dict = search_console_ai_share_instance.to_dict()
# create an instance of SearchConsoleAiShare from a dict
search_console_ai_share_from_dict = SearchConsoleAiShare.from_dict(search_console_ai_share_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



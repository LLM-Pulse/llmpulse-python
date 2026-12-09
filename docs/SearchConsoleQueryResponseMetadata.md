# SearchConsoleQueryResponseMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_incomplete_date** | **date** |  | [optional] 
**first_incomplete_hour** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_query_response_metadata import SearchConsoleQueryResponseMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleQueryResponseMetadata from a JSON string
search_console_query_response_metadata_instance = SearchConsoleQueryResponseMetadata.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleQueryResponseMetadata.to_json())

# convert the object into a dict
search_console_query_response_metadata_dict = search_console_query_response_metadata_instance.to_dict()
# create an instance of SearchConsoleQueryResponseMetadata from a dict
search_console_query_response_metadata_from_dict = SearchConsoleQueryResponseMetadata.from_dict(search_console_query_response_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



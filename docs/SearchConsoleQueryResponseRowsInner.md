# SearchConsoleQueryResponseRowsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **List[str]** |  | [optional] 
**clicks** | **int** |  | [optional] 
**impressions** | **int** |  | [optional] 
**ctr** | **float** |  | [optional] 
**position** | **float** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_query_response_rows_inner import SearchConsoleQueryResponseRowsInner

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleQueryResponseRowsInner from a JSON string
search_console_query_response_rows_inner_instance = SearchConsoleQueryResponseRowsInner.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleQueryResponseRowsInner.to_json())

# convert the object into a dict
search_console_query_response_rows_inner_dict = search_console_query_response_rows_inner_instance.to_dict()
# create an instance of SearchConsoleQueryResponseRowsInner from a dict
search_console_query_response_rows_inner_from_dict = SearchConsoleQueryResponseRowsInner.from_dict(search_console_query_response_rows_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



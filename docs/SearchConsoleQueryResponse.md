# SearchConsoleQueryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**var_property** | [**SearchConsoleQueryResponseProperty**](SearchConsoleQueryResponseProperty.md) |  | [optional] 
**query** | **Dict[str, object]** |  | [optional] 
**cached** | **bool** |  | [optional] 
**fetched_at** | **datetime** |  | [optional] 
**response_aggregation_type** | **str** |  | [optional] 
**metadata** | [**SearchConsoleQueryResponseMetadata**](SearchConsoleQueryResponseMetadata.md) |  | [optional] 
**columns** | [**List[SearchConsoleQueryResponseColumnsInner]**](SearchConsoleQueryResponseColumnsInner.md) |  | [optional] 
**rows** | [**List[SearchConsoleQueryResponseRowsInner]**](SearchConsoleQueryResponseRowsInner.md) |  | [optional] 
**row_count** | **int** |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_query_response import SearchConsoleQueryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleQueryResponse from a JSON string
search_console_query_response_instance = SearchConsoleQueryResponse.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleQueryResponse.to_json())

# convert the object into a dict
search_console_query_response_dict = search_console_query_response_instance.to_dict()
# create an instance of SearchConsoleQueryResponse from a dict
search_console_query_response_from_dict = SearchConsoleQueryResponse.from_dict(search_console_query_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



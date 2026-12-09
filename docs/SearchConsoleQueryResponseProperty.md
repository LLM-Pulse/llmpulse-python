# SearchConsoleQueryResponseProperty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**platform** | **str** |  | [optional] 
**handle** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_query_response_property import SearchConsoleQueryResponseProperty

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleQueryResponseProperty from a JSON string
search_console_query_response_property_instance = SearchConsoleQueryResponseProperty.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleQueryResponseProperty.to_json())

# convert the object into a dict
search_console_query_response_property_dict = search_console_query_response_property_instance.to_dict()
# create an instance of SearchConsoleQueryResponseProperty from a dict
search_console_query_response_property_from_dict = SearchConsoleQueryResponseProperty.from_dict(search_console_query_response_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



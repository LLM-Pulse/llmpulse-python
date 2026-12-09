# SearchConsoleSchemaResponsePropertiesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**primary** | **bool** |  | [optional] 
**type** | **str** |  | [optional] 
**platform** | **str** |  | [optional] 
**handle** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**last_synced_at** | **datetime** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_schema_response_properties_inner import SearchConsoleSchemaResponsePropertiesInner

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleSchemaResponsePropertiesInner from a JSON string
search_console_schema_response_properties_inner_instance = SearchConsoleSchemaResponsePropertiesInner.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleSchemaResponsePropertiesInner.to_json())

# convert the object into a dict
search_console_schema_response_properties_inner_dict = search_console_schema_response_properties_inner_instance.to_dict()
# create an instance of SearchConsoleSchemaResponsePropertiesInner from a dict
search_console_schema_response_properties_inner_from_dict = SearchConsoleSchemaResponsePropertiesInner.from_dict(search_console_schema_response_properties_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# SearchConsoleSchemaResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**provider** | **str** |  | [optional] 
**docs_url** | **str** |  | [optional] 
**properties** | [**List[SearchConsoleSchemaResponsePropertiesInner]**](SearchConsoleSchemaResponsePropertiesInner.md) |  | [optional] 
**query_language** | **str** |  | [optional] 
**allowed_fields** | **List[str]** |  | [optional] 
**types** | **List[str]** |  | [optional] 
**scopes** | **List[str]** |  | [optional] 
**dimensions** | **List[str]** |  | [optional] 
**filter_operators** | **List[str]** |  | [optional] 
**aggregation_types** | **List[str]** |  | [optional] 
**data_states** | **List[str]** |  | [optional] 
**rules** | **List[str]** |  | [optional] 
**examples** | [**List[SearchConsoleSchemaResponseExamplesInner]**](SearchConsoleSchemaResponseExamplesInner.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.search_console_schema_response import SearchConsoleSchemaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchConsoleSchemaResponse from a JSON string
search_console_schema_response_instance = SearchConsoleSchemaResponse.from_json(json)
# print the JSON string representation of the object
print(SearchConsoleSchemaResponse.to_json())

# convert the object into a dict
search_console_schema_response_dict = search_console_schema_response_instance.to_dict()
# create an instance of SearchConsoleSchemaResponse from a dict
search_console_schema_response_from_dict = SearchConsoleSchemaResponse.from_dict(search_console_schema_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



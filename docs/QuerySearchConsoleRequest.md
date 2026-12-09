# QuerySearchConsoleRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**var_property** | **str** | Optional single Search Console property id from GET /search_console/properties (omit for primary). | [optional] 
**query** | **object** | Google Search Analytics API v1 searchAnalytics.query JSON body (see GET /search_console/schema). Deliberately untyped so generated clients accept native camelCase objects. | 

## Example

```python
from llmpulse.models.query_search_console_request import QuerySearchConsoleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of QuerySearchConsoleRequest from a JSON string
query_search_console_request_instance = QuerySearchConsoleRequest.from_json(json)
# print the JSON string representation of the object
print(QuerySearchConsoleRequest.to_json())

# convert the object into a dict
query_search_console_request_dict = query_search_console_request_instance.to_dict()
# create an instance of QuerySearchConsoleRequest from a dict
query_search_console_request_from_dict = QuerySearchConsoleRequest.from_dict(query_search_console_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



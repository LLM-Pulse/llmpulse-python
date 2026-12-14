# QuerySiteCrawlUrls200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**total** | **int** |  | 
**limit** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**query_ms** | **int** |  | [optional] 
**compiled_filters** | **List[object]** |  | [optional] 
**data** | **List[object]** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.query_site_crawl_urls200_response import QuerySiteCrawlUrls200Response

# TODO update the JSON string below
json = "{}"
# create an instance of QuerySiteCrawlUrls200Response from a JSON string
query_site_crawl_urls200_response_instance = QuerySiteCrawlUrls200Response.from_json(json)
# print the JSON string representation of the object
print(QuerySiteCrawlUrls200Response.to_json())

# convert the object into a dict
query_site_crawl_urls200_response_dict = query_site_crawl_urls200_response_instance.to_dict()
# create an instance of QuerySiteCrawlUrls200Response from a dict
query_site_crawl_urls200_response_from_dict = QuerySiteCrawlUrls200Response.from_dict(query_site_crawl_urls200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



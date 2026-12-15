# QuerySiteCrawlUrlsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**filter_groups** | **List[List[object]]** |  | [optional] 
**preset** | **str** |  | [optional] 
**issue_code** | **str** |  | [optional] 
**nl_query** | **str** |  | [optional] 
**search** | **str** |  | [optional] 
**dimension_id** | **int** |  | [optional] 
**segment** | **str** |  | [optional] 
**select** | **List[str]** |  | [optional] 
**sort** | **str** |  | [optional] 
**direction** | **str** |  | [optional] 
**limit** | **int** |  | [optional] [default to 50]
**offset** | **int** |  | [optional] [default to 0]
**logs_days** | **int** |  | [optional] [default to 30]

## Example

```python
from llmpulse.models.query_site_crawl_urls_request import QuerySiteCrawlUrlsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of QuerySiteCrawlUrlsRequest from a JSON string
query_site_crawl_urls_request_instance = QuerySiteCrawlUrlsRequest.from_json(json)
# print the JSON string representation of the object
print(QuerySiteCrawlUrlsRequest.to_json())

# convert the object into a dict
query_site_crawl_urls_request_dict = query_site_crawl_urls_request_instance.to_dict()
# create an instance of QuerySiteCrawlUrlsRequest from a dict
query_site_crawl_urls_request_from_dict = QuerySiteCrawlUrlsRequest.from_dict(query_site_crawl_urls_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# GetSiteCrawlLogsJoin200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**has_logs** | **bool** |  | [optional] 
**kpis** | **object** |  | [optional] 
**quadrants** | **object** |  | [optional] 
**bot_waste** | **List[object]** |  | [optional] 
**top_waste_urls** | **List[object]** |  | [optional] 
**top_orphan_urls** | **List[object]** |  | [optional] 
**query_ms** | **int** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.get_site_crawl_logs_join200_response import GetSiteCrawlLogsJoin200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSiteCrawlLogsJoin200Response from a JSON string
get_site_crawl_logs_join200_response_instance = GetSiteCrawlLogsJoin200Response.from_json(json)
# print the JSON string representation of the object
print(GetSiteCrawlLogsJoin200Response.to_json())

# convert the object into a dict
get_site_crawl_logs_join200_response_dict = get_site_crawl_logs_join200_response_instance.to_dict()
# create an instance of GetSiteCrawlLogsJoin200Response from a dict
get_site_crawl_logs_join200_response_from_dict = GetSiteCrawlLogsJoin200Response.from_dict(get_site_crawl_logs_join200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



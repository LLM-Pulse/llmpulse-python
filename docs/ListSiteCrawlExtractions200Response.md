# ListSiteCrawlExtractions200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**total** | **int** |  | 
**data** | **List[object]** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.list_site_crawl_extractions200_response import ListSiteCrawlExtractions200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListSiteCrawlExtractions200Response from a JSON string
list_site_crawl_extractions200_response_instance = ListSiteCrawlExtractions200Response.from_json(json)
# print the JSON string representation of the object
print(ListSiteCrawlExtractions200Response.to_json())

# convert the object into a dict
list_site_crawl_extractions200_response_dict = list_site_crawl_extractions200_response_instance.to_dict()
# create an instance of ListSiteCrawlExtractions200Response from a dict
list_site_crawl_extractions200_response_from_dict = ListSiteCrawlExtractions200Response.from_dict(list_site_crawl_extractions200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



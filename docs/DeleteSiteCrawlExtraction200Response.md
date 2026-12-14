# DeleteSiteCrawlExtraction200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**deleted** | **bool** |  | 
**id** | **int** |  | 
**slug** | **str** |  | [optional] 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.delete_site_crawl_extraction200_response import DeleteSiteCrawlExtraction200Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteSiteCrawlExtraction200Response from a JSON string
delete_site_crawl_extraction200_response_instance = DeleteSiteCrawlExtraction200Response.from_json(json)
# print the JSON string representation of the object
print(DeleteSiteCrawlExtraction200Response.to_json())

# convert the object into a dict
delete_site_crawl_extraction200_response_dict = delete_site_crawl_extraction200_response_instance.to_dict()
# create an instance of DeleteSiteCrawlExtraction200Response from a dict
delete_site_crawl_extraction200_response_from_dict = DeleteSiteCrawlExtraction200Response.from_dict(delete_site_crawl_extraction200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



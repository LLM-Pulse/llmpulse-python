# CreateSiteCrawlExtraction201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**extraction** | **object** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.create_site_crawl_extraction201_response import CreateSiteCrawlExtraction201Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSiteCrawlExtraction201Response from a JSON string
create_site_crawl_extraction201_response_instance = CreateSiteCrawlExtraction201Response.from_json(json)
# print the JSON string representation of the object
print(CreateSiteCrawlExtraction201Response.to_json())

# convert the object into a dict
create_site_crawl_extraction201_response_dict = create_site_crawl_extraction201_response_instance.to_dict()
# create an instance of CreateSiteCrawlExtraction201Response from a dict
create_site_crawl_extraction201_response_from_dict = CreateSiteCrawlExtraction201Response.from_dict(create_site_crawl_extraction201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



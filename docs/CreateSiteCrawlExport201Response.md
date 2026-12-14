# CreateSiteCrawlExport201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**run_id** | **int** |  | 
**export** | **object** |  | 
**request_id** | **str** |  | 

## Example

```python
from llmpulse.models.create_site_crawl_export201_response import CreateSiteCrawlExport201Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSiteCrawlExport201Response from a JSON string
create_site_crawl_export201_response_instance = CreateSiteCrawlExport201Response.from_json(json)
# print the JSON string representation of the object
print(CreateSiteCrawlExport201Response.to_json())

# convert the object into a dict
create_site_crawl_export201_response_dict = create_site_crawl_export201_response_instance.to_dict()
# create an instance of CreateSiteCrawlExport201Response from a dict
create_site_crawl_export201_response_from_dict = CreateSiteCrawlExport201Response.from_dict(create_site_crawl_export201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# CreateSiteCrawlExportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**dataset** | **str** |  | [optional] [default to 'urls']
**file_format** | **str** |  | [optional] [default to 'csv.gz']
**filter_groups** | **List[List[object]]** |  | [optional] 
**preset** | **str** |  | [optional] 
**issue_code** | **str** |  | [optional] 
**search** | **str** |  | [optional] 
**dimension_id** | **int** |  | [optional] 
**segment** | **str** |  | [optional] 
**select** | **List[str]** |  | [optional] 
**include_extractions** | **bool** |  | [optional] [default to False]
**inline** | **bool** |  | [optional] [default to False]

## Example

```python
from llmpulse.models.create_site_crawl_export_request import CreateSiteCrawlExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSiteCrawlExportRequest from a JSON string
create_site_crawl_export_request_instance = CreateSiteCrawlExportRequest.from_json(json)
# print the JSON string representation of the object
print(CreateSiteCrawlExportRequest.to_json())

# convert the object into a dict
create_site_crawl_export_request_dict = create_site_crawl_export_request_instance.to_dict()
# create an instance of CreateSiteCrawlExportRequest from a dict
create_site_crawl_export_request_from_dict = CreateSiteCrawlExportRequest.from_dict(create_site_crawl_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



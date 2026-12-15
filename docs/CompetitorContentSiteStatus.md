# CompetitorContentSiteStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_id** | **int** |  | 
**brand_name** | **str** |  | 
**domain** | **str** |  | 
**host** | **str** |  | 
**status** | **str** |  | 
**known_pages** | **int** |  | 
**last_checked_at** | **datetime** |  | 
**redirects_to** | **str** |  | 

## Example

```python
from llmpulse.models.competitor_content_site_status import CompetitorContentSiteStatus

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorContentSiteStatus from a JSON string
competitor_content_site_status_instance = CompetitorContentSiteStatus.from_json(json)
# print the JSON string representation of the object
print(CompetitorContentSiteStatus.to_json())

# convert the object into a dict
competitor_content_site_status_dict = competitor_content_site_status_instance.to_dict()
# create an instance of CompetitorContentSiteStatus from a dict
competitor_content_site_status_from_dict = CompetitorContentSiteStatus.from_dict(competitor_content_site_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# UrlSegmentationsListResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**limits** | [**UrlSegmentationLimits**](UrlSegmentationLimits.md) |  | [optional] 
**total** | **int** |  | [optional] 
**data** | [**List[UrlSegmentationDimension]**](UrlSegmentationDimension.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentations_list_response import UrlSegmentationsListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationsListResponse from a JSON string
url_segmentations_list_response_instance = UrlSegmentationsListResponse.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationsListResponse.to_json())

# convert the object into a dict
url_segmentations_list_response_dict = url_segmentations_list_response_instance.to_dict()
# create an instance of UrlSegmentationsListResponse from a dict
url_segmentations_list_response_from_dict = UrlSegmentationsListResponse.from_dict(url_segmentations_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



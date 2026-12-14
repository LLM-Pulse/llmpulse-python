# UrlSegmentationUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**name** | **str** |  | [optional] 
**strip_www** | **bool** |  | [optional] 
**other_label** | **str** |  | [optional] 
**rules** | [**List[UrlSegmentationRule]**](UrlSegmentationRule.md) |  | [optional] 
**dsl_source** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_update_request import UrlSegmentationUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationUpdateRequest from a JSON string
url_segmentation_update_request_instance = UrlSegmentationUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationUpdateRequest.to_json())

# convert the object into a dict
url_segmentation_update_request_dict = url_segmentation_update_request_instance.to_dict()
# create an instance of UrlSegmentationUpdateRequest from a dict
url_segmentation_update_request_from_dict = UrlSegmentationUpdateRequest.from_dict(url_segmentation_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



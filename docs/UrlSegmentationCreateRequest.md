# UrlSegmentationCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**name** | **str** |  | 
**slug** | **str** |  | [optional] 
**strip_www** | **bool** |  | [optional] [default to True]
**other_label** | **str** |  | [optional] 
**rules** | [**List[UrlSegmentationRule]**](UrlSegmentationRule.md) |  | [optional] 
**dsl_source** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_create_request import UrlSegmentationCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationCreateRequest from a JSON string
url_segmentation_create_request_instance = UrlSegmentationCreateRequest.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationCreateRequest.to_json())

# convert the object into a dict
url_segmentation_create_request_dict = url_segmentation_create_request_instance.to_dict()
# create an instance of UrlSegmentationCreateRequest from a dict
url_segmentation_create_request_from_dict = UrlSegmentationCreateRequest.from_dict(url_segmentation_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



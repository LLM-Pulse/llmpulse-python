# UrlSegmentationDeleteResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**deleted** | **bool** |  | [optional] 
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_delete_response import UrlSegmentationDeleteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationDeleteResponse from a JSON string
url_segmentation_delete_response_instance = UrlSegmentationDeleteResponse.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationDeleteResponse.to_json())

# convert the object into a dict
url_segmentation_delete_response_dict = url_segmentation_delete_response_instance.to_dict()
# create an instance of UrlSegmentationDeleteResponse from a dict
url_segmentation_delete_response_from_dict = UrlSegmentationDeleteResponse.from_dict(url_segmentation_delete_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



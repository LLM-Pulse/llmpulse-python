# UrlSegmentationPreviewSegment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** |  | [optional] 
**slug** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**color** | **str** |  | [optional] 
**is_other** | **bool** |  | [optional] 
**url_count** | **int** |  | [optional] 
**requests** | **int** |  | [optional] 
**url_share_pct** | **float** |  | [optional] 
**request_share_pct** | **float** |  | [optional] 
**sample_urls** | [**List[UrlSegmentationSampleUrl]**](UrlSegmentationSampleUrl.md) |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_preview_segment import UrlSegmentationPreviewSegment

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationPreviewSegment from a JSON string
url_segmentation_preview_segment_instance = UrlSegmentationPreviewSegment.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationPreviewSegment.to_json())

# convert the object into a dict
url_segmentation_preview_segment_dict = url_segmentation_preview_segment_instance.to_dict()
# create an instance of UrlSegmentationPreviewSegment from a dict
url_segmentation_preview_segment_from_dict = UrlSegmentationPreviewSegment.from_dict(url_segmentation_preview_segment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



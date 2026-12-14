# UrlSegmentationPreviewResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**valid** | **bool** |  | [optional] 
**total_urls** | **int** |  | [optional] 
**total_requests** | **int** |  | [optional] 
**matched_urls** | **int** |  | [optional] 
**matched_requests** | **int** |  | [optional] 
**coverage_urls_pct** | **float** |  | [optional] 
**coverage_requests_pct** | **float** |  | [optional] 
**sample_source** | **str** |  | [optional] 
**truncated** | **bool** |  | [optional] 
**query_stripped_warning** | **bool** |  | [optional] 
**duration_ms** | **float** |  | [optional] 
**dsl_source** | **str** |  | [optional] 
**segments** | [**List[UrlSegmentationPreviewSegment]**](UrlSegmentationPreviewSegment.md) |  | [optional] 
**unmatched_urls** | [**List[UrlSegmentationSampleUrl]**](UrlSegmentationSampleUrl.md) |  | [optional] 
**suggested_additions** | [**List[UrlSegmentationSuggestedAddition]**](UrlSegmentationSuggestedAddition.md) | Present when suggest_unmatched&#x3D;true; validated additive AI rule suggestions covering unmatched URLs. | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_preview_response import UrlSegmentationPreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationPreviewResponse from a JSON string
url_segmentation_preview_response_instance = UrlSegmentationPreviewResponse.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationPreviewResponse.to_json())

# convert the object into a dict
url_segmentation_preview_response_dict = url_segmentation_preview_response_instance.to_dict()
# create an instance of UrlSegmentationPreviewResponse from a dict
url_segmentation_preview_response_from_dict = UrlSegmentationPreviewResponse.from_dict(url_segmentation_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



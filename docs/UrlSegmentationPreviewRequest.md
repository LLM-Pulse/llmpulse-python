# UrlSegmentationPreviewRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**rules** | [**List[UrlSegmentationRule]**](UrlSegmentationRule.md) |  | [optional] 
**dsl_source** | **str** |  | [optional] 
**strip_www** | **bool** |  | [optional] [default to True]
**other_label** | **str** |  | [optional] 
**suggest_unmatched** | **bool** | When true, generates validated additive AI rule suggestions covering unmatched URLs while keeping existing rules intact. They use the monthly LLM Pulse Agent allowance of the account. | [optional] [default to False]

## Example

```python
from llmpulse.models.url_segmentation_preview_request import UrlSegmentationPreviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationPreviewRequest from a JSON string
url_segmentation_preview_request_instance = UrlSegmentationPreviewRequest.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationPreviewRequest.to_json())

# convert the object into a dict
url_segmentation_preview_request_dict = url_segmentation_preview_request_instance.to_dict()
# create an instance of UrlSegmentationPreviewRequest from a dict
url_segmentation_preview_request_from_dict = UrlSegmentationPreviewRequest.from_dict(url_segmentation_preview_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



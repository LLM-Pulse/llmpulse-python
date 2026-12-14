# UrlSegmentationSuggestedAddition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**target_slug** | **str** |  | [optional] 
**target_name** | **str** |  | [optional] 
**rule** | [**UrlSegmentationRule**](UrlSegmentationRule.md) |  | [optional] 
**add_clauses** | **List[List[UrlSegmentationCondition]]** |  | [optional] 
**dsl_snippet** | **str** |  | [optional] 
**added_urls** | **int** |  | [optional] 
**added_requests** | **int** |  | [optional] 
**added_url_share_pct** | **float** |  | [optional] 
**added_request_share_pct** | **float** |  | [optional] 
**sample_matched_urls** | [**List[UrlSegmentationSampleUrl]**](UrlSegmentationSampleUrl.md) |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_suggested_addition import UrlSegmentationSuggestedAddition

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationSuggestedAddition from a JSON string
url_segmentation_suggested_addition_instance = UrlSegmentationSuggestedAddition.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationSuggestedAddition.to_json())

# convert the object into a dict
url_segmentation_suggested_addition_dict = url_segmentation_suggested_addition_instance.to_dict()
# create an instance of UrlSegmentationSuggestedAddition from a dict
url_segmentation_suggested_addition_from_dict = UrlSegmentationSuggestedAddition.from_dict(url_segmentation_suggested_addition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



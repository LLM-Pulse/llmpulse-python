# UrlSegmentationSampleUrl


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | [optional] 
**path** | **str** |  | [optional] 
**requests** | **int** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_sample_url import UrlSegmentationSampleUrl

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationSampleUrl from a JSON string
url_segmentation_sample_url_instance = UrlSegmentationSampleUrl.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationSampleUrl.to_json())

# convert the object into a dict
url_segmentation_sample_url_dict = url_segmentation_sample_url_instance.to_dict()
# create an instance of UrlSegmentationSampleUrl from a dict
url_segmentation_sample_url_from_dict = UrlSegmentationSampleUrl.from_dict(url_segmentation_sample_url_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# UrlSegmentationMutationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional] 
**dimension** | [**UrlSegmentationDimension**](UrlSegmentationDimension.md) |  | [optional] 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.url_segmentation_mutation_response import UrlSegmentationMutationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UrlSegmentationMutationResponse from a JSON string
url_segmentation_mutation_response_instance = UrlSegmentationMutationResponse.from_json(json)
# print the JSON string representation of the object
print(UrlSegmentationMutationResponse.to_json())

# convert the object into a dict
url_segmentation_mutation_response_dict = url_segmentation_mutation_response_instance.to_dict()
# create an instance of UrlSegmentationMutationResponse from a dict
url_segmentation_mutation_response_from_dict = UrlSegmentationMutationResponse.from_dict(url_segmentation_mutation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



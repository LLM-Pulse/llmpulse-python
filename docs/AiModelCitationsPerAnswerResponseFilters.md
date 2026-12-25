# AiModelCitationsPerAnswerResponseFilters

The prompt filters the counts were computed with, as the server resolved them. A filter that was not given is left out.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | Comma-separated country codes | [optional] 
**location_id** | **str** | Comma-separated location ids or none | [optional] 
**language_code** | **str** | Comma-separated language codes | [optional] 
**collection_id** | **str** | Comma-separated collection ids | [optional] 
**prompt_type** | **str** | Comma-separated prompt types | [optional] 
**brand_kind** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.ai_model_citations_per_answer_response_filters import AiModelCitationsPerAnswerResponseFilters

# TODO update the JSON string below
json = "{}"
# create an instance of AiModelCitationsPerAnswerResponseFilters from a JSON string
ai_model_citations_per_answer_response_filters_instance = AiModelCitationsPerAnswerResponseFilters.from_json(json)
# print the JSON string representation of the object
print(AiModelCitationsPerAnswerResponseFilters.to_json())

# convert the object into a dict
ai_model_citations_per_answer_response_filters_dict = ai_model_citations_per_answer_response_filters_instance.to_dict()
# create an instance of AiModelCitationsPerAnswerResponseFilters from a dict
ai_model_citations_per_answer_response_filters_from_dict = AiModelCitationsPerAnswerResponseFilters.from_dict(ai_model_citations_per_answer_response_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



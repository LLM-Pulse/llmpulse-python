# AiModelCitationsPerAnswerResponseByModelInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **int** | Finished answers with a result | 
**average_citations** | **float** | Cited URLs per answer, background sources included | 
**no_citations_rate** | **float** |  | 
**more_than_5_rate** | **float** |  | 
**more_than_10_rate** | **float** |  | 
**citations** | **int** | URLs cited in the answers, background sources included; a URL counts once per answer | 
**visible_citations** | **int** | The part of citations the answers show, without background sources | 
**average_visible_citations** | **float** | Visible citations per answer | 
**no_citations** | **int** | Answers that cite no URL | 
**more_than_5** | **int** | Answers that cite more than 5 URLs | 
**more_than_10** | **int** | Answers that cite more than 10 URLs | 
**distribution** | [**AiModelCitationTotalsAllOfDistribution**](AiModelCitationTotalsAllOfDistribution.md) |  | 
**model** | **str** |  | 

## Example

```python
from llmpulse.models.ai_model_citations_per_answer_response_by_model_inner import AiModelCitationsPerAnswerResponseByModelInner

# TODO update the JSON string below
json = "{}"
# create an instance of AiModelCitationsPerAnswerResponseByModelInner from a JSON string
ai_model_citations_per_answer_response_by_model_inner_instance = AiModelCitationsPerAnswerResponseByModelInner.from_json(json)
# print the JSON string representation of the object
print(AiModelCitationsPerAnswerResponseByModelInner.to_json())

# convert the object into a dict
ai_model_citations_per_answer_response_by_model_inner_dict = ai_model_citations_per_answer_response_by_model_inner_instance.to_dict()
# create an instance of AiModelCitationsPerAnswerResponseByModelInner from a dict
ai_model_citations_per_answer_response_by_model_inner_from_dict = AiModelCitationsPerAnswerResponseByModelInner.from_dict(ai_model_citations_per_answer_response_by_model_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AiModelCitationsPerAnswerResponseChartInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **int** | Finished answers with a result | 
**average_citations** | **float** | Cited URLs per answer, background sources included | 
**no_citations_rate** | **float** |  | 
**more_than_5_rate** | **float** |  | 
**more_than_10_rate** | **float** |  | 
**var_date** | **date** | First day of the tracking period | 
**model** | **str** |  | 

## Example

```python
from llmpulse.models.ai_model_citations_per_answer_response_chart_inner import AiModelCitationsPerAnswerResponseChartInner

# TODO update the JSON string below
json = "{}"
# create an instance of AiModelCitationsPerAnswerResponseChartInner from a JSON string
ai_model_citations_per_answer_response_chart_inner_instance = AiModelCitationsPerAnswerResponseChartInner.from_json(json)
# print the JSON string representation of the object
print(AiModelCitationsPerAnswerResponseChartInner.to_json())

# convert the object into a dict
ai_model_citations_per_answer_response_chart_inner_dict = ai_model_citations_per_answer_response_chart_inner_instance.to_dict()
# create an instance of AiModelCitationsPerAnswerResponseChartInner from a dict
ai_model_citations_per_answer_response_chart_inner_from_dict = AiModelCitationsPerAnswerResponseChartInner.from_dict(ai_model_citations_per_answer_response_chart_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



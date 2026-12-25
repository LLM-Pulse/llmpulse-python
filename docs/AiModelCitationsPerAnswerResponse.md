# AiModelCitationsPerAnswerResponse

How many URLs each AI model cites in the project's answers. The window starts at the tracking period holding its first day, and summary, by_model and chart count that same window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**var_from** | **datetime** | Start of the tracking period holding the first day asked for | 
**to** | **datetime** |  | 
**cadence** | **str** | The account&#39;s current tracking cadence: daily, weekly or monthly. Chart periods before a switch from weekly to daily stay weekly. | 
**filters** | [**AiModelCitationsPerAnswerResponseFilters**](AiModelCitationsPerAnswerResponseFilters.md) |  | 
**summary** | [**AiModelCitationTotals**](AiModelCitationTotals.md) |  | 
**by_model** | [**List[AiModelCitationsPerAnswerResponseByModelInner]**](AiModelCitationsPerAnswerResponseByModelInner.md) | One row per model read, in the order of the AI Model Insights page. A model without answers in the window keeps its row, with counts at 0 and averages and rates null. | 
**chart** | [**List[AiModelCitationsPerAnswerResponseChartInner]**](AiModelCitationsPerAnswerResponseChartInner.md) | One row per tracking period and model holding an answer, oldest first. A period in which a model did not answer has no row for it; a rate of 0 is a real 0. | 
**request_id** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.ai_model_citations_per_answer_response import AiModelCitationsPerAnswerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AiModelCitationsPerAnswerResponse from a JSON string
ai_model_citations_per_answer_response_instance = AiModelCitationsPerAnswerResponse.from_json(json)
# print the JSON string representation of the object
print(AiModelCitationsPerAnswerResponse.to_json())

# convert the object into a dict
ai_model_citations_per_answer_response_dict = ai_model_citations_per_answer_response_instance.to_dict()
# create an instance of AiModelCitationsPerAnswerResponse from a dict
ai_model_citations_per_answer_response_from_dict = AiModelCitationsPerAnswerResponse.from_dict(ai_model_citations_per_answer_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



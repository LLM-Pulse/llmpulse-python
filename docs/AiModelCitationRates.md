# AiModelCitationRates

Answers, their average number of citations and the share of them under or over each limit. A rate is a percentage of the answers. Averages and rates are null with no answer behind them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **int** | Finished answers with a result | 
**average_citations** | **float** | Cited URLs per answer, background sources included | 
**no_citations_rate** | **float** |  | 
**more_than_5_rate** | **float** |  | 
**more_than_10_rate** | **float** |  | 

## Example

```python
from llmpulse.models.ai_model_citation_rates import AiModelCitationRates

# TODO update the JSON string below
json = "{}"
# create an instance of AiModelCitationRates from a JSON string
ai_model_citation_rates_instance = AiModelCitationRates.from_json(json)
# print the JSON string representation of the object
print(AiModelCitationRates.to_json())

# convert the object into a dict
ai_model_citation_rates_dict = ai_model_citation_rates_instance.to_dict()
# create an instance of AiModelCitationRates from a dict
ai_model_citation_rates_from_dict = AiModelCitationRates.from_dict(ai_model_citation_rates_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



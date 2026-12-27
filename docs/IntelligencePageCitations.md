# IntelligencePageCitations

The AI answers to the project's prompts that cite the page in published_url, from the AI models the project tracks now. Null while the task is not published, and for whoever may not see the project's citations. It shows how citations moved, not why

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**counted_from** | **date** | First day counted, the one after published_on; at most the last six months | 
**cited_answers** | **int** | Answers since counted_from that cite the page. An answer counts once | 
**answers** | **int** | All the answers since counted_from. 0 until the first ones arrive | 
**citation_rate** | **float** | cited_answers as a percentage of answers; null without answers | 
**first_cited_on** | **date** | Day of the first of those answers; null while none cites it | 
**by_model** | [**List[IntelligencePageCitationsByModelInner]**](IntelligencePageCitationsByModelInner.md) |  | 
**granularity** | **str** | What each entry of over_time covers: week, or month for projects tracked monthly | 
**over_time** | [**List[IntelligencePageCitationsOverTimeInner]**](IntelligencePageCitationsOverTimeInner.md) | Answers citing the page, by the first day of each week or month with answers, those of before included when some cited it then | 
**before** | [**IntelligencePageCitationsBefore**](IntelligencePageCitationsBefore.md) |  | 

## Example

```python
from llmpulse.models.intelligence_page_citations import IntelligencePageCitations

# TODO update the JSON string below
json = "{}"
# create an instance of IntelligencePageCitations from a JSON string
intelligence_page_citations_instance = IntelligencePageCitations.from_json(json)
# print the JSON string representation of the object
print(IntelligencePageCitations.to_json())

# convert the object into a dict
intelligence_page_citations_dict = intelligence_page_citations_instance.to_dict()
# create an instance of IntelligencePageCitations from a dict
intelligence_page_citations_from_dict = IntelligencePageCitations.from_dict(intelligence_page_citations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



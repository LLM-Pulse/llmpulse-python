# ProjectDetailsAllOfBingWebmasterSites


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | The site, as Bing Webmaster Tools names it (e.g. https://example.com/) | 
**primary** | **bool** | True for the site a read without site reads | 

## Example

```python
from llmpulse.models.project_details_all_of_bing_webmaster_sites import ProjectDetailsAllOfBingWebmasterSites

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectDetailsAllOfBingWebmasterSites from a JSON string
project_details_all_of_bing_webmaster_sites_instance = ProjectDetailsAllOfBingWebmasterSites.from_json(json)
# print the JSON string representation of the object
print(ProjectDetailsAllOfBingWebmasterSites.to_json())

# convert the object into a dict
project_details_all_of_bing_webmaster_sites_dict = project_details_all_of_bing_webmaster_sites_instance.to_dict()
# create an instance of ProjectDetailsAllOfBingWebmasterSites from a dict
project_details_all_of_bing_webmaster_sites_from_dict = ProjectDetailsAllOfBingWebmasterSites.from_dict(project_details_all_of_bing_webmaster_sites_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



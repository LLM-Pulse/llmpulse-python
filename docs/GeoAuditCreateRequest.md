# GeoAuditCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | 
**target** | **str** | The page URL to audit | 
**audit_types** | **List[str]** | One or more creatable audit types (content_readiness, discoverability); each becomes its own audit and starts its first run. Site-wide readiness, robots.txt, crawlability and schema are retired from GEO Audits and live under /agent_readiness | 
**cadence** | **str** | once (default). Creatable audit types run once only; weekly and monthly cadences are rejected with 422 ERR_INVALID_PARAM | [optional] 

## Example

```python
from llmpulse.models.geo_audit_create_request import GeoAuditCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GeoAuditCreateRequest from a JSON string
geo_audit_create_request_instance = GeoAuditCreateRequest.from_json(json)
# print the JSON string representation of the object
print(GeoAuditCreateRequest.to_json())

# convert the object into a dict
geo_audit_create_request_dict = geo_audit_create_request_instance.to_dict()
# create an instance of GeoAuditCreateRequest from a dict
geo_audit_create_request_from_dict = GeoAuditCreateRequest.from_dict(geo_audit_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



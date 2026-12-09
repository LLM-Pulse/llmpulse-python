# UpdateProjectDraftRequestOwnedMedia

Social/app URLs for the owned_media step (Growth+)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**youtube_channel_url** | **str** |  | [optional] 
**instagram_profile_url** | **str** |  | [optional] 
**facebook_page_url** | **str** |  | [optional] 
**tiktok_profile_url** | **str** |  | [optional] 
**x_profile_url** | **str** |  | [optional] 
**threads_profile_url** | **str** |  | [optional] 
**app_store_url** | **str** |  | [optional] 
**google_play_url** | **str** |  | [optional] 

## Example

```python
from llmpulse.models.update_project_draft_request_owned_media import UpdateProjectDraftRequestOwnedMedia

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateProjectDraftRequestOwnedMedia from a JSON string
update_project_draft_request_owned_media_instance = UpdateProjectDraftRequestOwnedMedia.from_json(json)
# print the JSON string representation of the object
print(UpdateProjectDraftRequestOwnedMedia.to_json())

# convert the object into a dict
update_project_draft_request_owned_media_dict = update_project_draft_request_owned_media_instance.to_dict()
# create an instance of UpdateProjectDraftRequestOwnedMedia from a dict
update_project_draft_request_owned_media_from_dict = UpdateProjectDraftRequestOwnedMedia.from_dict(update_project_draft_request_owned_media_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



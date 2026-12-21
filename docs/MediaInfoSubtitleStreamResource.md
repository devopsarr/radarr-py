# MediaInfoSubtitleStreamResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | [optional] 
**format** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**forced** | **bool** |  | [optional] 
**hearing_impaired** | **bool** |  | [optional] 

## Example

```python
from radarr.models.media_info_subtitle_stream_resource import MediaInfoSubtitleStreamResource

# TODO update the JSON string below
json = "{}"
# create an instance of MediaInfoSubtitleStreamResource from a JSON string
media_info_subtitle_stream_resource_instance = MediaInfoSubtitleStreamResource.from_json(json)
# print the JSON string representation of the object
print(MediaInfoSubtitleStreamResource.to_json())

# convert the object into a dict
media_info_subtitle_stream_resource_dict = media_info_subtitle_stream_resource_instance.to_dict()
# create an instance of MediaInfoSubtitleStreamResource from a dict
media_info_subtitle_stream_resource_from_dict = MediaInfoSubtitleStreamResource.from_dict(media_info_subtitle_stream_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



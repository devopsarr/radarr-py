# MediaInfoAudioStreamResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | [optional] 
**codec** | **str** |  | [optional] 
**profile** | **str** |  | [optional] 
**bitrate** | **int** |  | [optional] 
**channels** | **float** |  | [optional] 
**channel_positions** | **str** |  | [optional] 
**title** | **str** |  | [optional] 

## Example

```python
from radarr.models.media_info_audio_stream_resource import MediaInfoAudioStreamResource

# TODO update the JSON string below
json = "{}"
# create an instance of MediaInfoAudioStreamResource from a JSON string
media_info_audio_stream_resource_instance = MediaInfoAudioStreamResource.from_json(json)
# print the JSON string representation of the object
print(MediaInfoAudioStreamResource.to_json())

# convert the object into a dict
media_info_audio_stream_resource_dict = media_info_audio_stream_resource_instance.to_dict()
# create an instance of MediaInfoAudioStreamResource from a dict
media_info_audio_stream_resource_from_dict = MediaInfoAudioStreamResource.from_dict(media_info_audio_stream_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PipelinePatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | **dict[str, object]** | Metadata | [optional] 
**properties** | [**PipelineNoAddr**](PipelineNoAddr.md) |  | 

## Example

```python
from ionoscloud_logging.models.pipeline_patch import PipelinePatch

# TODO update the JSON string below
json = "{}"
# create an instance of PipelinePatch from a JSON string
pipeline_patch_instance = PipelinePatch.from_json(json)
# print the JSON string representation of the object
print(PipelinePatch.to_json())

# convert the object into a dict
pipeline_patch_dict = pipeline_patch_instance.to_dict()
# create an instance of PipelinePatch from a dict
pipeline_patch_from_dict = PipelinePatch.from_dict(pipeline_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



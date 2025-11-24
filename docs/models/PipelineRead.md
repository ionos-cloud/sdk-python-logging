# PipelineRead


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID (UUID) of the Pipeline. | 
**type** | **str** | The type of the resource. | 
**href** | **str** | The URL of the Pipeline. | 
**metadata** | [**MetadataWithStatus**](MetadataWithStatus.md) |  | 
**properties** | [**Pipeline**](Pipeline.md) |  | 

## Example

```python
from ionoscloud_logging.models.pipeline_read import PipelineRead

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineRead from a JSON string
pipeline_read_instance = PipelineRead.from_json(json)
# print the JSON string representation of the object
print(PipelineRead.to_json())

# convert the object into a dict
pipeline_read_dict = pipeline_read_instance.to_dict()
# create an instance of PipelineRead from a dict
pipeline_read_from_dict = PipelineRead.from_dict(pipeline_read_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



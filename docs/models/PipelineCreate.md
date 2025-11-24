# PipelineCreate

A pipeline consists of the building blocks of a centralized logging system including supported log agents and log sources and also public endpoints to push and access logs. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**properties** | [**PipelineNoAddr**](PipelineNoAddr.md) |  | 

## Example

```python
from ionoscloud_logging.models.pipeline_create import PipelineCreate

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineCreate from a JSON string
pipeline_create_instance = PipelineCreate.from_json(json)
# print the JSON string representation of the object
print(PipelineCreate.to_json())

# convert the object into a dict
pipeline_create_dict = pipeline_create_instance.to_dict()
# create an instance of PipelineCreate from a dict
pipeline_create_from_dict = PipelineCreate.from_dict(pipeline_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



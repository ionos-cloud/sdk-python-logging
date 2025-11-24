# PipelineNoAddr

A pipeline consists of the building blocks of a centralized logging system including supported log agents and log sources and also public endpoints to push and access logs. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the pipeline. Must be not more that 20 characters long.  | 
**logs** | [**list[PipelineNoAddrLogsInner]**](PipelineNoAddrLogsInner.md) |  | [optional] 

## Example

```python
from ionoscloud_logging.models.pipeline_no_addr import PipelineNoAddr

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineNoAddr from a JSON string
pipeline_no_addr_instance = PipelineNoAddr.from_json(json)
# print the JSON string representation of the object
print(PipelineNoAddr.to_json())

# convert the object into a dict
pipeline_no_addr_dict = pipeline_no_addr_instance.to_dict()
# create an instance of PipelineNoAddr from a dict
pipeline_no_addr_from_dict = PipelineNoAddr.from_dict(pipeline_no_addr_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



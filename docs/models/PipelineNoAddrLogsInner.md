# PipelineNoAddrLogsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** | The source of the logs. Could be one of the following: &#x60;generic&#x60;, &#x60;kubernetes&#x60;, &#x60;docker&#x60;, &#x60;systemd&#x60;.  | 
**tag** | **str** | The tag of the logs. Tag represents a short alphanumeric badge (3–20 characters). It must contain only letters and digits, with no special characters or spaces.  | 
**protocol** | **str** | The protocol used to send logs. Could be one of the following: &#x60;http&#x60;, &#x60;tcp&#x60;.  | 
**destinations** | [**list[PipelineNoAddrLogsInnerDestinationsInner]**](PipelineNoAddrLogsInnerDestinationsInner.md) |  | 

## Example

```python
from ionoscloud_logging.models.pipeline_no_addr_logs_inner import PipelineNoAddrLogsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineNoAddrLogsInner from a JSON string
pipeline_no_addr_logs_inner_instance = PipelineNoAddrLogsInner.from_json(json)
# print the JSON string representation of the object
print(PipelineNoAddrLogsInner.to_json())

# convert the object into a dict
pipeline_no_addr_logs_inner_dict = pipeline_no_addr_logs_inner_instance.to_dict()
# create an instance of PipelineNoAddrLogsInner from a dict
pipeline_no_addr_logs_inner_from_dict = PipelineNoAddrLogsInner.from_dict(pipeline_no_addr_logs_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



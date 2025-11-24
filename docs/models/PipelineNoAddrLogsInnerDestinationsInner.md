# PipelineNoAddrLogsInnerDestinationsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The type of the destination. Could be one of the following: &#x60;loki&#x60;.  | 
**retention_in_days** | **int** | The retention period of the logs in days. Could be one of the following: 0, 7, 14, 30.  | 

## Example

```python
from ionoscloud_logging.models.pipeline_no_addr_logs_inner_destinations_inner import PipelineNoAddrLogsInnerDestinationsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineNoAddrLogsInnerDestinationsInner from a JSON string
pipeline_no_addr_logs_inner_destinations_inner_instance = PipelineNoAddrLogsInnerDestinationsInner.from_json(json)
# print the JSON string representation of the object
print(PipelineNoAddrLogsInnerDestinationsInner.to_json())

# convert the object into a dict
pipeline_no_addr_logs_inner_destinations_inner_dict = pipeline_no_addr_logs_inner_destinations_inner_instance.to_dict()
# create an instance of PipelineNoAddrLogsInnerDestinationsInner from a dict
pipeline_no_addr_logs_inner_destinations_inner_from_dict = PipelineNoAddrLogsInnerDestinationsInner.from_dict(pipeline_no_addr_logs_inner_destinations_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



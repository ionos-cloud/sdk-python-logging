# Pipeline


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the pipeline. Must be not more that 20 characters long.  | 
**logs** | [**list[PipelineNoAddrLogsInner]**](PipelineNoAddrLogsInner.md) |  | [optional] 
**tcp_address** | **str** | The TCP address of the pipeline. This is the address to which logs are sent using the TCP protocol.  | [optional] 
**http_address** | **str** | The HTTP address of the pipeline. This is the address to which logs are sent using the HTTP protocol.  | [optional] 
**grafana_address** | **str** | The Grafana address is where user can access their logs, create dashboards, and set up alerts.  | [optional] 
**resource_tier** | **str** |  | [optional] 
**key** | **str** | The key is shared once and is used to authenticate the logs sent to the pipeline.  | [optional] 

## Example

```python
from ionoscloud_logging.models.pipeline import Pipeline

# TODO update the JSON string below
json = "{}"
# create an instance of Pipeline from a JSON string
pipeline_instance = Pipeline.from_json(json)
# print the JSON string representation of the object
print(Pipeline.to_json())

# convert the object into a dict
pipeline_dict = pipeline_instance.to_dict()
# create an instance of Pipeline from a dict
pipeline_from_dict = Pipeline.from_dict(pipeline_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



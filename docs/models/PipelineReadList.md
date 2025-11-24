# PipelineReadList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | The offset specified in the request (if none was specified, the default offset is 0).  | [readonly] 
**limit** | **int** | The limit specified in the request (if none was specified, use the endpoint&#39;s default pagination limit).  | [readonly] 
**links** | [**Links**](Links.md) |  | 
**id** | **str** | ID of the list of Pipeline resources. | 
**type** | **str** | The type of the resource. | 
**href** | **str** | The URL of the list of Pipeline resources. | 
**items** | [**list[PipelineRead]**](PipelineRead.md) | The list of Pipeline resources. | [optional] 

## Example

```python
from ionoscloud_logging.models.pipeline_read_list import PipelineReadList

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineReadList from a JSON string
pipeline_read_list_instance = PipelineReadList.from_json(json)
# print the JSON string representation of the object
print(PipelineReadList.to_json())

# convert the object into a dict
pipeline_read_list_dict = pipeline_read_list_instance.to_dict()
# create an instance of PipelineReadList from a dict
pipeline_read_list_from_dict = PipelineReadList.from_dict(pipeline_read_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



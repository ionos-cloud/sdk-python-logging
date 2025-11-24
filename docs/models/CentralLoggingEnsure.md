# CentralLoggingEnsure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metadata** | **dict[str, object]** | Metadata | [optional] 
**properties** | [**CentralLogging**](CentralLogging.md) |  | 

## Example

```python
from ionoscloud_logging.models.central_logging_ensure import CentralLoggingEnsure

# TODO update the JSON string below
json = "{}"
# create an instance of CentralLoggingEnsure from a JSON string
central_logging_ensure_instance = CentralLoggingEnsure.from_json(json)
# print the JSON string representation of the object
print(CentralLoggingEnsure.to_json())

# convert the object into a dict
central_logging_ensure_dict = central_logging_ensure_instance.to_dict()
# create an instance of CentralLoggingEnsure from a dict
central_logging_ensure_from_dict = CentralLoggingEnsure.from_dict(central_logging_ensure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



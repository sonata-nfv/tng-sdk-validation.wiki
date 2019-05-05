The `tng-sdk-validate` tool can validate descriptors in four levels

* Syntax `-s`
* Integrity `-i`
* Topology `-t`
* Custom rules `-c`
* `Note`: Topology validation only can be used in VNFD and NSD due to the rest of descriptors do not form internal networks.

Every level includes the previous, i.e. if integrity validation is selected, the tool will check syntax first. In the same way, if topology is selected, syntax and integrity will be checked first.
## Syntax
The syntax validation checks that the descriptors follow correctly the schemas. For example, it checks all the required fields in the schemas exist in the descriptors. The schemas acts as base of the descriptors, they restrict the fields which the descriptor must contain.

The library **jsonschema** is used to validate the correct form of them. 
* `Note:` Although the descriptors are in YAML format, it is possible to validate them with jsonschema because JSON is a subset of YAML. 

```
jsonschema.validate(descriptor, schema)
```

## Integrity
Integrity validation checks that all the fields have correct values. Duplicated ID in fields, time durations with negative values, two units using the same PORT...
```
#Example of YML that will pass the syntax validation 
#but not the integrity validation
connection_points:
  - id: "mgmt"
    interface: "ipv4"
    type: "management"
  - id: "mgmt"
    interface: "ipv4"
    type: "management"
  - id: "output"
    interface: "ipv4"
    type: "external"
```
Every descriptor has different fields, so the integrity validation is different in every case. It is important to mention that when `--service` validation is invoked, the tool will validate the NSD and the VNFD associated to it.

## Topology

## Custom rules


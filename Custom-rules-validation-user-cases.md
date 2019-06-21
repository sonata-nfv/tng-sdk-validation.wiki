# Introduction
The custom rules validation allows the user to test serveral options in his own **vnfd descriptors**. To perform the validation it is necessary to include a YAML document with the rules which will be applied.

The following sections contain the supported rules with examples explaining the way to use that rules in the YAML file.

*`Note` The name of the rule is related with the position of the field in the [vnfd schema](https://github.com/sonata-nfv/tng-schema/blob/master/function-descriptor/vnfd-schema.yml)
## Ram size
### vdu_resource_requirements_ram_size
### vdu_resource_requisrements_ram_size_unit

## Number of CPUS
### vdu_resource_requirements_cpu_vcpus

## Storage size
### vdu_resource_rquirements_storage_size
### vdu_resource_requirements_storage_size_unit

## Bandwidth of the interface
### vdu_resource_requirements_network_network_interface_bandwidth
### vdu_resource_requirements_network_network_interface_bandwidth_unit

## Type of virtualization method
### vdu_vm_resource_format
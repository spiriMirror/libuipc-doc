

# Class uipc::diff\_sim::UpdateParameterFeature



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**diff\_sim**](namespaceuipc_1_1diff__sim.md) **>** [**UpdateParameterFeature**](classuipc_1_1diff__sim_1_1UpdateParameterFeature.md)








Inherits the following classes: [uipc::core::Feature](classuipc_1_1core_1_1Feature.md)
































## Public Static Attributes

| Type | Name |
| ---: | :--- |
|  std::string\_view | [**FeatureName**](#variable-featurename)   = `"diff\_sim/update\_parameter"`<br> |










































## Public Functions

| Type | Name |
| ---: | :--- |
|   | [**UpdateParameterFeature**](#function-updateparameterfeature) (S&lt; [**UpdateParameterFeatureOverrider**](classuipc_1_1diff__sim_1_1UpdateParameterFeatureOverrider.md) &gt; overrider) <br> |
|  void | [**update**](#function-update) ([**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) in\_aim\_P) <br> |




## Public Functions inherited from uipc::core::IFeature

See [uipc::core::IFeature](classuipc_1_1core_1_1IFeature.md)

| Type | Name |
| ---: | :--- |
|  std::string\_view | [**name**](classuipc_1_1core_1_1IFeature.md#function-name) () const<br> |
|  std::string\_view | [**type\_name**](classuipc_1_1core_1_1IFeature.md#function-type_name) () const<br> |
| virtual  | [**~IFeature**](classuipc_1_1core_1_1IFeature.md#function-ifeature) () = default<br> |








































































## Protected Functions inherited from uipc::core::IFeature

See [uipc::core::IFeature](classuipc_1_1core_1_1IFeature.md)

| Type | Name |
| ---: | :--- |
| virtual void | [**do\_on\_required**](classuipc_1_1core_1_1IFeature.md#function-do_on_required) () const = 0<br> |
| virtual std::string\_view | [**get\_name**](classuipc_1_1core_1_1IFeature.md#function-get_name) () const = 0<br> |
| virtual std::string\_view | [**get\_type\_name**](classuipc_1_1core_1_1IFeature.md#function-get_type_name) () const = 0<br> |








## Public Static Attributes Documentation




### variable FeatureName 

```C++
std::string_view uipc::diff_sim::UpdateParameterFeature::FeatureName;
```




<hr>
## Public Functions Documentation




### function UpdateParameterFeature 

```C++
uipc::diff_sim::UpdateParameterFeature::UpdateParameterFeature (
    S< UpdateParameterFeatureOverrider > overrider
) 
```




<hr>



### function update 

```C++
void uipc::diff_sim::UpdateParameterFeature::update (
    backend::BufferView in_aim_P
) 
```



Apply physical parameter values at frame zero. Invalid inputs must not be committed. 


        

<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/diff_sim/update_parameter_feature.h`


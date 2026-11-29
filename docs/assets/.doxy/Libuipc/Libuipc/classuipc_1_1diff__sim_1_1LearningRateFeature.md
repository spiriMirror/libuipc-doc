

# Class uipc::diff\_sim::LearningRateFeature



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**diff\_sim**](namespaceuipc_1_1diff__sim.md) **>** [**LearningRateFeature**](classuipc_1_1diff__sim_1_1LearningRateFeature.md)








Inherits the following classes: [uipc::core::Feature](classuipc_1_1core_1_1Feature.md)
































## Public Static Attributes

| Type | Name |
| ---: | :--- |
|  std::string\_view | [**FeatureName**](#variable-featurename)   = `"diff\_sim/learning\_rate"`<br> |










































## Public Functions

| Type | Name |
| ---: | :--- |
|   | [**LearningRateFeature**](#function-learningratefeature) (S&lt; [**LearningRateFeatureOverrider**](classuipc_1_1diff__sim_1_1LearningRateFeatureOverrider.md) &gt; overrider) <br> |
|  Float | [**learning\_rate**](#function-learning_rate) ([**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) in\_aim\_parms) <br> |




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
std::string_view uipc::diff_sim::LearningRateFeature::FeatureName;
```




<hr>
## Public Functions Documentation




### function LearningRateFeature 

```C++
uipc::diff_sim::LearningRateFeature::LearningRateFeature (
    S< LearningRateFeatureOverrider > overrider
) 
```




<hr>



### function learning\_rate 

```C++
Float uipc::diff_sim::LearningRateFeature::learning_rate (
    backend::BufferView in_aim_parms
) 
```



Return the admissible fraction of the proposed frame-zero parameter update. 


        

<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/diff_sim/learning_rate_feature.h`


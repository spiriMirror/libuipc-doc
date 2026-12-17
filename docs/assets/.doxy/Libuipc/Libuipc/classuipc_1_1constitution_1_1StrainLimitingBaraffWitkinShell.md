

# Class uipc::constitution::StrainLimitingBaraffWitkinShell



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**constitution**](namespaceuipc_1_1constitution.md) **>** [**StrainLimitingBaraffWitkinShell**](classuipc_1_1constitution_1_1StrainLimitingBaraffWitkinShell.md)



[More...](#detailed-description)

* `#include <strain_limiting_baraff_witkin.h>`



Inherits the following classes: [uipc::constitution::FiniteElementConstitution](classuipc_1_1constitution_1_1FiniteElementConstitution.md)










































































## Public Functions

| Type | Name |
| ---: | :--- |
|   | [**StrainLimitingBaraffWitkinShell**](#function-strainlimitingbaraffwitkinshell) (const Json & config=default\_config()) noexcept<br> |
|  void | [**apply\_to**](#function-apply_to-13) ([**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & sc, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & stretch\_a\_moduli, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & stretch\_b\_moduli, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & shear\_moduli, Float mass\_density=2e2, Float thickness=0.001\_m, Float strain\_rate=100.0) const<br> |
|  void | [**apply\_to**](#function-apply_to-23) ([**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & sc, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & stretch\_moduli, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & shear\_moduli, Float mass\_density=2e2, Float thickness=0.001\_m, Float strain\_rate=100.0) const<br> |
|  void | [**apply\_to**](#function-apply_to-33) ([**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & sc, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & moduli=ElasticModuli2D::youngs\_poisson(1.0\_MPa, 0.49), Float mass\_density=2e2, Float thickness=0.001\_m, Float strain\_rate=100.0) const<br> |




## Public Functions inherited from uipc::constitution::IConstitution

See [uipc::constitution::IConstitution](classuipc_1_1constitution_1_1IConstitution.md)

| Type | Name |
| ---: | :--- |
|  std::string\_view | [**name**](classuipc_1_1constitution_1_1IConstitution.md#function-name) () noexcept const<br> |
|  std::string\_view | [**type**](classuipc_1_1constitution_1_1IConstitution.md#function-type) () noexcept const<br> |
|  U64 | [**uid**](classuipc_1_1constitution_1_1IConstitution.md#function-uid) () noexcept const<br> |
|  const [**builtin::UIDInfo**](structuipc_1_1builtin_1_1UIDInfo.md) & | [**uid\_info**](classuipc_1_1constitution_1_1IConstitution.md#function-uid_info) () noexcept const<br> |
| virtual  | [**~IConstitution**](classuipc_1_1constitution_1_1IConstitution.md#function-iconstitution) () = default<br> |


## Public Static Functions

| Type | Name |
| ---: | :--- |
|  Json | [**default\_config**](#function-default_config) () noexcept<br> |


































































## Protected Functions

| Type | Name |
| ---: | :--- |
| virtual U64 | [**get\_uid**](#function-get_uid) () noexcept override const<br> |


## Protected Functions inherited from uipc::constitution::FiniteElementConstitution

See [uipc::constitution::FiniteElementConstitution](classuipc_1_1constitution_1_1FiniteElementConstitution.md)

| Type | Name |
| ---: | :--- |
|  void | [**apply\_to**](classuipc_1_1constitution_1_1FiniteElementConstitution.md#function-apply_to) ([**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & sc, Float mass\_density, Float thickness=0.0) const<br> |


## Protected Functions inherited from uipc::constitution::IConstitution

See [uipc::constitution::IConstitution](classuipc_1_1constitution_1_1IConstitution.md)

| Type | Name |
| ---: | :--- |
| virtual U64 | [**get\_uid**](classuipc_1_1constitution_1_1IConstitution.md#function-get_uid) () noexcept const = 0<br> |








## Detailed Description


Tensile stiffness (cubic energy term) = base stretch stiffness \* strain\_rate. This allows softer compression while resisting stretch, helping reduce membrane locking. The default strain\_rate is 100. 


    
## Public Functions Documentation




### function StrainLimitingBaraffWitkinShell 

```C++
uipc::constitution::StrainLimitingBaraffWitkinShell::StrainLimitingBaraffWitkinShell (
    const Json & config=default_config()
) noexcept
```




<hr>



### function apply\_to [1/3]

```C++
void uipc::constitution::StrainLimitingBaraffWitkinShell::apply_to (
    geometry::SimplicialComplex & sc,
    const ElasticModuli2D & stretch_a_moduli,
    const ElasticModuli2D & stretch_b_moduli,
    const ElasticModuli2D & shear_moduli,
    Float mass_density=2e2,
    Float thickness=0.001_m,
    Float strain_rate=100.0
) const
```



Set independent stretch along rest-frame axes a=(1,0) and b=(0,1), plus shear. Each stretch coefficient is E\*(2r)/(1-nu^2). The Poisson inputs tune stiffness without coupling the two normal strains. 

**Parameters:**


* `strain_rate` Tensile stiffness (cubic energy term) = base stretch stiffness
  * strain\_rate (default 100). Softer compression helps reduce membrane locking. 






        

<hr>



### function apply\_to [2/3]

```C++
void uipc::constitution::StrainLimitingBaraffWitkinShell::apply_to (
    geometry::SimplicialComplex & sc,
    const ElasticModuli2D & stretch_moduli,
    const ElasticModuli2D & shear_moduli,
    Float mass_density=2e2,
    Float thickness=0.001_m,
    Float strain_rate=100.0
) const
```



Set stretch and shear separately. Stretch uses twice the one-sided collision offset r. Shear is an independently calibrated 2D coefficient. Both stretch directions share one coefficient. Reapplication clears any independent b-direction override previously set by the overload above. 

**Parameters:**


* `strain_rate` Tensile stiffness (cubic energy term) = base stretch stiffness
  * strain\_rate (default 100). Softer compression helps reduce membrane locking. 






        

<hr>



### function apply\_to [3/3]

```C++
inline void uipc::constitution::StrainLimitingBaraffWitkinShell::apply_to (
    geometry::SimplicialComplex & sc,
    const ElasticModuli2D & moduli=ElasticModuli2D::youngs_poisson(1.0_MPa, 0.49),
    Float mass_density=2e2,
    Float thickness=0.001_m,
    Float strain_rate=100.0
) const
```



Use one moduli pair for stretch and shear. 

**Parameters:**


* `strain_rate` Tensile stiffness (cubic energy term) = base stretch stiffness
  * strain\_rate (default 100). Softer compression helps reduce membrane locking. 






        

<hr>
## Public Static Functions Documentation




### function default\_config 

```C++
static Json uipc::constitution::StrainLimitingBaraffWitkinShell::default_config () noexcept
```




<hr>
## Protected Functions Documentation




### function get\_uid 

```C++
virtual U64 uipc::constitution::StrainLimitingBaraffWitkinShell::get_uid () noexcept override const
```



Implements [*uipc::constitution::IConstitution::get\_uid*](classuipc_1_1constitution_1_1IConstitution.md#function-get_uid)


<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/constitution/strain_limiting_baraff_witkin.h`


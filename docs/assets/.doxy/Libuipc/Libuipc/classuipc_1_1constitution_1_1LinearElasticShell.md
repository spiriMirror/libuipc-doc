

# Class uipc::constitution::LinearElasticShell



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**constitution**](namespaceuipc_1_1constitution.md) **>** [**LinearElasticShell**](classuipc_1_1constitution_1_1LinearElasticShell.md)








Inherits the following classes: [uipc::constitution::NeoHookeanShell](classuipc_1_1constitution_1_1NeoHookeanShell.md)






























































































## Public Functions

| Type | Name |
| ---: | :--- |
|   | [**LinearElasticShell**](#function-linearelasticshell) (const Json & config=default\_config()) noexcept<br> |


## Public Functions inherited from uipc::constitution::NeoHookeanShell

See [uipc::constitution::NeoHookeanShell](classuipc_1_1constitution_1_1NeoHookeanShell.md)

| Type | Name |
| ---: | :--- |
|   | [**NeoHookeanShell**](classuipc_1_1constitution_1_1NeoHookeanShell.md#function-neohookeanshell) (const Json & config=default\_config()) noexcept<br> |
|  void | [**apply\_to**](classuipc_1_1constitution_1_1NeoHookeanShell.md#function-apply_to) ([**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & sc, const [**ElasticModuli2D**](classuipc_1_1constitution_1_1ElasticModuli2D.md) & moduli=ElasticModuli2D::youngs\_poisson(1.0\_MPa, 0.49), Float mass\_density=2e2, Float thickness=0.001\_m) const<br> |




## Public Functions inherited from uipc::constitution::IConstitution

See [uipc::constitution::IConstitution](classuipc_1_1constitution_1_1IConstitution.md)

| Type | Name |
| ---: | :--- |
|  std::string\_view | [**name**](classuipc_1_1constitution_1_1IConstitution.md#function-name) () noexcept const<br> |
|  std::string\_view | [**type**](classuipc_1_1constitution_1_1IConstitution.md#function-type) () noexcept const<br> |
|  U64 | [**uid**](classuipc_1_1constitution_1_1IConstitution.md#function-uid) () noexcept const<br> |
|  const [**builtin::UIDInfo**](structuipc_1_1builtin_1_1UIDInfo.md) & | [**uid\_info**](classuipc_1_1constitution_1_1IConstitution.md#function-uid_info) () noexcept const<br> |
| virtual  | [**~IConstitution**](classuipc_1_1constitution_1_1IConstitution.md#function-iconstitution) () = default<br> |




## Public Static Functions inherited from uipc::constitution::NeoHookeanShell

See [uipc::constitution::NeoHookeanShell](classuipc_1_1constitution_1_1NeoHookeanShell.md)

| Type | Name |
| ---: | :--- |
|  Json | [**default\_config**](classuipc_1_1constitution_1_1NeoHookeanShell.md#function-default_config) () noexcept<br> |






















































































## Protected Functions

| Type | Name |
| ---: | :--- |
| virtual U64 | [**get\_uid**](#function-get_uid) () noexcept override const<br> |


## Protected Functions inherited from uipc::constitution::NeoHookeanShell

See [uipc::constitution::NeoHookeanShell](classuipc_1_1constitution_1_1NeoHookeanShell.md)

| Type | Name |
| ---: | :--- |
| virtual U64 | [**get\_uid**](classuipc_1_1constitution_1_1NeoHookeanShell.md#function-get_uid) () noexcept override const<br> |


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










## Public Functions Documentation




### function LinearElasticShell 

```C++
uipc::constitution::LinearElasticShell::LinearElasticShell (
    const Json & config=default_config()
) noexcept
```




<hr>
## Protected Functions Documentation




### function get\_uid 

```C++
virtual U64 uipc::constitution::LinearElasticShell::get_uid () noexcept override const
```



Implements [*uipc::constitution::NeoHookeanShell::get\_uid*](classuipc_1_1constitution_1_1NeoHookeanShell.md#function-get_uid)


<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/constitution/linear_elastic_shell.h`


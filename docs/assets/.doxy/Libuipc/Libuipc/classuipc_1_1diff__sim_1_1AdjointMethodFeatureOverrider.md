

# Class uipc::diff\_sim::AdjointMethodFeatureOverrider



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**diff\_sim**](namespaceuipc_1_1diff__sim.md) **>** [**AdjointMethodFeatureOverrider**](classuipc_1_1diff__sim_1_1AdjointMethodFeatureOverrider.md)










































## Public Functions

| Type | Name |
| ---: | :--- |
| virtual void | [**do\_compute\_dLdP**](#function-do_compute_dldp-12) ([**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) out\_dLdP, [**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) in\_dLdx) = 0<br> |
| virtual void | [**do\_compute\_dLdP**](#function-do_compute_dldp-22) ([**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) out\_dLdP, [**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) in\_dLdx, bool static\_case) <br> |
| virtual void | [**do\_receive\_dofs**](#function-do_receive_dofs) ([**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) out\_dofs) = 0<br> |
| virtual void | [**do\_select\_dofs**](#function-do_select_dofs) (SizeT frame, [**backend::BufferView**](classuipc_1_1backend_1_1BufferView.md) in\_SDI) = 0<br> |
| virtual U64 | [**do\_trajectory\_version**](#function-do_trajectory_version) () const<br> |
| virtual  | [**~AdjointMethodFeatureOverrider**](#function-adjointmethodfeatureoverrider) () = default<br> |




























## Public Functions Documentation




### function do\_compute\_dLdP [1/2]

```C++
virtual void uipc::diff_sim::AdjointMethodFeatureOverrider::do_compute_dLdP (
    backend::BufferView out_dLdP,
    backend::BufferView in_dLdx
) = 0
```




<hr>



### function do\_compute\_dLdP [2/2]

```C++
virtual void uipc::diff_sim::AdjointMethodFeatureOverrider::do_compute_dLdP (
    backend::BufferView out_dLdP,
    backend::BufferView in_dLdx,
    bool static_case
) 
```




<hr>



### function do\_receive\_dofs 

```C++
virtual void uipc::diff_sim::AdjointMethodFeatureOverrider::do_receive_dofs (
    backend::BufferView out_dofs
) = 0
```




<hr>



### function do\_select\_dofs 

```C++
virtual void uipc::diff_sim::AdjointMethodFeatureOverrider::do_select_dofs (
    SizeT frame,
    backend::BufferView in_SDI
) = 0
```




<hr>



### function do\_trajectory\_version 

```C++
inline virtual U64 uipc::diff_sim::AdjointMethodFeatureOverrider::do_trajectory_version () const
```




<hr>



### function ~AdjointMethodFeatureOverrider 

```C++
virtual uipc::diff_sim::AdjointMethodFeatureOverrider::~AdjointMethodFeatureOverrider () = default
```




<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/diff_sim/adjoint_method_feature.h`


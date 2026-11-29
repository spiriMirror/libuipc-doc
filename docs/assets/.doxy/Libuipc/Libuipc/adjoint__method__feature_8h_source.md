

# File adjoint\_method\_feature.h

[**File List**](files.md) **>** [**diff\_sim**](dir_98c941875c7e3cb13f2b177552938e34.md) **>** [**adjoint\_method\_feature.h**](adjoint__method__feature_8h.md)

[Go to the documentation of this file](adjoint__method__feature_8h.md)


```C++
#pragma once
#include <uipc/core/feature.h>
#include <uipc/backend/buffer_view.h>

namespace uipc::diff_sim
{
class UIPC_CORE_API AdjointMethodFeatureOverrider
{
  public:
    virtual ~AdjointMethodFeatureOverrider() = default;
    virtual void do_select_dofs(SizeT frame, backend::BufferView in_SDI) = 0;
    virtual void do_receive_dofs(backend::BufferView out_dofs)           = 0;
    // Legacy backends can keep the two-buffer implementation. Backends with
    // a replaceable tape must also expose their native version.
    virtual U64  do_trajectory_version() const { return 0; }
    virtual void do_compute_dLdP(backend::BufferView out_dLdP,
                                 backend::BufferView in_dLdx) = 0;
    virtual void do_compute_dLdP(backend::BufferView out_dLdP,
                                 backend::BufferView in_dLdx,
                                 bool                static_case);
};

class UIPC_CORE_API AdjointMethodFeature final : public core::Feature
{
    class Impl;

  public:
    constexpr static std::string_view FeatureName = "diff_sim/adjoint_method";

    AdjointMethodFeature(S<AdjointMethodFeatureOverrider> overrider);

    void select_dofs(SizeT frame, backend::BufferView in_SDI);

    void receive_dofs(backend::BufferView out_Dofs);

    U64 trajectory_version() const;

    void compute_dLdP(backend::BufferView out_dLdP, backend::BufferView in_dLdX);
    void compute_dLdP(backend::BufferView out_dLdP, backend::BufferView in_dLdX, bool static_case);

  private:
    virtual std::string_view         get_name() const final override;
    S<AdjointMethodFeatureOverrider> m_impl;
    U64                              m_selection_version = 0;
};
}  // namespace uipc::diff_sim
```



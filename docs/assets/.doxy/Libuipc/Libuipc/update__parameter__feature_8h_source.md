

# File update\_parameter\_feature.h

[**File List**](files.md) **>** [**diff\_sim**](dir_98c941875c7e3cb13f2b177552938e34.md) **>** [**update\_parameter\_feature.h**](update__parameter__feature_8h.md)

[Go to the documentation of this file](update__parameter__feature_8h.md)


```C++
#pragma once
#include <uipc/core/feature.h>
#include <uipc/backend/buffer_view.h>

namespace uipc::diff_sim
{
class UIPC_CORE_API UpdateParameterFeatureOverrider
{
  public:
    virtual ~UpdateParameterFeatureOverrider()           = default;
    virtual void do_update(backend::BufferView in_aim_P) = 0;
};

class UIPC_CORE_API UpdateParameterFeature final : public core::Feature
{
  public:
    constexpr static std::string_view FeatureName = "diff_sim/update_parameter";

    UpdateParameterFeature(S<UpdateParameterFeatureOverrider> overrider);

    void update(backend::BufferView in_aim_P);

  private:
    virtual std::string_view           get_name() const final override;
    S<UpdateParameterFeatureOverrider> m_impl;
};
}  // namespace uipc::diff_sim
```



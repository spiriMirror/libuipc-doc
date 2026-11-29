

# File linear\_elastic\_shell.h

[**File List**](files.md) **>** [**constitution**](dir_e6404e629433dfdedefe8b8f43f6234d.md) **>** [**linear\_elastic\_shell.h**](linear__elastic__shell_8h.md)

[Go to the documentation of this file](linear__elastic__shell_8h.md)


```C++
#pragma once
#include <uipc/constitution/neo_hookean_shell.h>

namespace uipc::constitution
{
// Small-strain isotropic membrane. Material/thickness conventions match
// NeoHookeanShell; finite rigid rotations are outside the linear model.
class UIPC_CONSTITUTION_API LinearElasticShell final : public NeoHookeanShell
{
  public:
    LinearElasticShell(const Json& config = default_config()) noexcept;

  protected:
    U64 get_uid() const noexcept override;
};
}  // namespace uipc::constitution
```



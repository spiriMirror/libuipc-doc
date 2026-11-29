

# File backend\_name.h

[**File List**](files.md) **>** [**builtin**](dir_e46c520626162f9e42d80fd08f196511.md) **>** [**backend\_name.h**](backend__name_8h.md)

[Go to the documentation of this file](backend__name_8h.md)


```C++
#pragma once
#include <string_view>

#define UIPC_BUILTIN_BACKEND(name) constexpr std::string_view name = #name

namespace uipc::builtin
{
#include <uipc/builtin/details/backend_name.h>
}  // namespace uipc::builtin

#undef UIPC_BUILTIN_BACKEND
```





# File scene\_io.h

[**File List**](files.md) **>** [**include**](dir_d44c64559bbebec7f509842c48db8b23.md) **>** [**uipc**](dir_9f30510905f1286cc334e7ecdb1aceca.md) **>** [**io**](dir_852854ea57a318f61c10cfed1155dbd7.md) **>** [**scene\_io.h**](scene__io_8h.md)

[Go to the documentation of this file](scene__io_8h.md)


```C++
#pragma once
#include <uipc/common/smart_pointer.h>
#include <uipc/core/scene.h>
#include <uipc/common/exception.h>
#include <uipc/geometry/simplicial_complex.h>

namespace uipc::core
{
class UIPC_IO_API SceneIO
{
  public:
    SceneIO(Scene& scene);

    void write_surface(std::string_view filename);

    geometry::SimplicialComplex simplicial_surface(IndexT dim = -1) const;

    static Scene load(std::string_view filename);

    static void save(const Scene& scene, std::string_view filename);

    void save(std::string_view filename) const;

    void commit(const SceneSnapshot& reference, std::string_view filename);

    void update(std::string_view filename);

    Json to_json() const;

    static Scene from_json(const Json& json);

    Json commit_to_json(const SceneSnapshot& reference) const;

    void update_from_json(const Json& json);

  private:
    Scene& m_scene;
    void   write_surface_obj(std::string_view filename);
};

class UIPC_IO_API SceneSurfaceCache
{
    class Impl;

  public:
    enum class UpdateStatus : IndexT
    {
        Unchanged        = 0,
        PositionsUpdated = 1,
        TopologyRebuilt  = 2,
    };

    SceneSurfaceCache(Scene& scene, IndexT dim = 2);
    ~SceneSurfaceCache();
    SceneSurfaceCache(SceneSurfaceCache&&) noexcept;
    SceneSurfaceCache& operator=(SceneSurfaceCache&&) noexcept;
    SceneSurfaceCache(const SceneSurfaceCache&)            = delete;
    SceneSurfaceCache& operator=(const SceneSurfaceCache&) = delete;

    UpdateStatus update();

    void invalidate() noexcept;

    [[nodiscard]] const geometry::SimplicialComplex& surface() const noexcept;
    [[nodiscard]] S<geometry::SimplicialComplex> surface_shared() const noexcept;

    [[nodiscard]] span<const Vector3>      positions() const noexcept;
    [[nodiscard]] S<const vector<Vector3>> positions_buffer() const noexcept;

    [[nodiscard]] IndexT dim() const noexcept;

  private:
    U<Impl> m_impl;
};

class UIPC_IO_API SceneIOError : public Exception
{
  public:
    using Exception::Exception;
};
}  // namespace uipc::core
```



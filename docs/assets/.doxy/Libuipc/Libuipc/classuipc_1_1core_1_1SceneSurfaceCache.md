

# Class uipc::core::SceneSurfaceCache



[**ClassList**](annotated.md) **>** [**uipc**](namespaceuipc.md) **>** [**core**](namespaceuipc_1_1core.md) **>** [**SceneSurfaceCache**](classuipc_1_1core_1_1SceneSurfaceCache.md)






















## Public Types

| Type | Name |
| ---: | :--- |
| enum IndexT | [**UpdateStatus**](#enum-updatestatus)  <br> |




















## Public Functions

| Type | Name |
| ---: | :--- |
|   | [**SceneSurfaceCache**](#function-scenesurfacecache-13) ([**Scene**](classuipc_1_1core_1_1Scene.md) & scene, IndexT dim=2) <br> |
|   | [**SceneSurfaceCache**](#function-scenesurfacecache-23) (SceneSurfaceCache &&) noexcept<br> |
|   | [**SceneSurfaceCache**](#function-scenesurfacecache-33) (const SceneSurfaceCache &) = delete<br> |
|  IndexT | [**dim**](#function-dim) () noexcept const<br>_Target simplex dimension (-1, 0, 1, or 2)._  |
|  void | [**invalidate**](#function-invalidate) () noexcept<br>_Force a full surface and cache rebuild on the next_ [_**update()**_](classuipc_1_1core_1_1SceneSurfaceCache.md#function-update) _._ |
|  SceneSurfaceCache & | [**operator=**](#function-operator) (SceneSurfaceCache &&) noexcept<br> |
|  SceneSurfaceCache & | [**operator=**](#function-operator_1) (const SceneSurfaceCache &) = delete<br> |
|  span&lt; const Vector3 &gt; | [**positions**](#function-positions) () noexcept const<br>_Contiguous world-space surface vertex positions kept up to date by_ [_**update()**_](classuipc_1_1core_1_1SceneSurfaceCache.md#function-update) _._ |
|  S&lt; const vector&lt; Vector3 &gt; &gt; | [**positions\_buffer**](#function-positions_buffer) () noexcept const<br> |
|  const [**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) & | [**surface**](#function-surface) () noexcept const<br>_Merged surface mesh from the latest topology rebuild._  |
|  S&lt; [**geometry::SimplicialComplex**](classuipc_1_1geometry_1_1SimplicialComplex.md) &gt; | [**surface\_shared**](#function-surface_shared) () noexcept const<br> |
|  UpdateStatus | [**update**](#function-update) () <br>_Synchronize cached surface positions and topology with the scene._  |
|   | [**~SceneSurfaceCache**](#function-scenesurfacecache) () <br> |




























## Public Types Documentation




### enum UpdateStatus 

```C++
enum uipc::core::SceneSurfaceCache::UpdateStatus {
    Unchanged = 0,
    PositionsUpdated = 1,
    TopologyRebuilt = 2
};
```




<hr>
## Public Functions Documentation




### function SceneSurfaceCache [1/3]

```C++
uipc::core::SceneSurfaceCache::SceneSurfaceCache (
    Scene & scene,
    IndexT dim=2
) 
```




<hr>



### function SceneSurfaceCache [2/3]

```C++
uipc::core::SceneSurfaceCache::SceneSurfaceCache (
    SceneSurfaceCache &&
) noexcept
```




<hr>



### function SceneSurfaceCache [3/3]

```C++
uipc::core::SceneSurfaceCache::SceneSurfaceCache (
    const SceneSurfaceCache &
) = delete
```




<hr>



### function dim 

_Target simplex dimension (-1, 0, 1, or 2)._ 
```C++
IndexT uipc::core::SceneSurfaceCache::dim () noexcept const
```




<hr>



### function invalidate 

_Force a full surface and cache rebuild on the next_ [_**update()**_](classuipc_1_1core_1_1SceneSurfaceCache.md#function-update) _._
```C++
void uipc::core::SceneSurfaceCache::invalidate () noexcept
```




<hr>



### function operator= 

```C++
SceneSurfaceCache & uipc::core::SceneSurfaceCache::operator= (
    SceneSurfaceCache &&
) noexcept
```




<hr>



### function operator= 

```C++
SceneSurfaceCache & uipc::core::SceneSurfaceCache::operator= (
    const SceneSurfaceCache &
) = delete
```




<hr>



### function positions 

_Contiguous world-space surface vertex positions kept up to date by_ [_**update()**_](classuipc_1_1core_1_1SceneSurfaceCache.md#function-update) _._
```C++
span< const Vector3 > uipc::core::SceneSurfaceCache::positions () noexcept const
```




<hr>



### function positions\_buffer 

```C++
S< const vector< Vector3 > > uipc::core::SceneSurfaceCache::positions_buffer () noexcept const
```




<hr>



### function surface 

_Merged surface mesh from the latest topology rebuild._ 
```C++
const geometry::SimplicialComplex & uipc::core::SceneSurfaceCache::surface () noexcept const
```




<hr>



### function surface\_shared 

```C++
S< geometry::SimplicialComplex > uipc::core::SceneSurfaceCache::surface_shared () noexcept const
```




<hr>



### function update 

_Synchronize cached surface positions and topology with the scene._ 
```C++
UpdateStatus uipc::core::SceneSurfaceCache::update () 
```



Tracks geometry slot identity, instance/vertex/edge/triangle counts, and attribute modification timestamps (topo, is\_surf, thickness). When topology is unchanged, only geometries with modified positions or transforms are re-gathered into the contiguous position buffer. When topology changes, the merged surface is rebuilt cleanly. 


        

<hr>



### function ~SceneSurfaceCache 

```C++
uipc::core::SceneSurfaceCache::~SceneSurfaceCache () 
```




<hr>

------------------------------
The documentation for this class was generated from the following file `include/uipc/io/scene_io.h`


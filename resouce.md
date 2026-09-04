# Resource & Descriptor


`Resource descriptors` and `descriptor heaps` are key concepts of a new resource binding model introduced in Direct3D12. A descriptor is a `small` block of data that fully describes an object to the `GPU`, in a GPU specific opaque format. 

## Descriptor

### `shader-visisble`.

For GPU to be able to <font color = red>access</font> descriptors in the heap, the heap must be `shader-visisble`.

- shader visible heap types: 
  - CBV_SRV_UAV 
  - SAMPLER
- shader not visible heap types:
  - RTV(Render Target views)
  - DSV (Depth Stencil Views)


 Index Buffer Views (`IBVs`), Vertex Buffer Views (`VBVs`), and Stream Output Views (`SOVs`) are passed directly to API methods, are <font color =red> do not</font> have specific heap types.


### MEMEORY

The `size` of the CPU-only descriptor heap is only limited by the available `CPU memory`. The size of the shader-visible descriptor heap has more strict limitations.  

CBV_SRV_UAV heap can hold as many as 1,000,000 descriptors or more, the maximum number of samplers in a shader-visible descriptor heap is only 2048 . As a result, not all `descriptor handles` can be stored in a shader-visible descriptor heap, and it is responsibility of D3D12 application to make sure that all descriptor handles required for rendering are in GPU-visible heaps. 

## Descriptor heap
Descriptor heap is essentially `an array` of descriptors.

所有的heaps都对 CPU可见.也可以对heap设置CPU访问的权限(write combined、write back等).

创建有些要求: CBV、UAV、和SRV可以在同一个heap.但是Samplers不能和CBV、UAV、SRV共享一个heap.所以一般有零个heap,一个是公用一个samplers用.

heap只能供CPU修改,GPU不能修改.

### 几个关键函数和结构体介绍

```cpp
 struct D3D12_DESCRIPTOR_HEAP_DESC
 {
    D3D12_DESCRIPTOR_HEAP_TYPE Type;  // type of descriptor heap.
    UINT NumDescriptors;
    D3D12_DESCRIPTOR_HEAP_FLAGS Flags; //options for a heap.(D3D12_DESCRIPTOR_HEAP_FLAG_NONE : D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE )
    UINT NodeMask;
} 	D3D12_DESCRIPTOR_HEAP_DESC;

//type of heap
enum D3D12_HEAP_TYPE
{
    D3D12_HEAP_TYPE_DEFAULT	= 1, //GPU 带宽最高，**CPU 完全不能访问**
    D3D12_HEAP_TYPE_UPLOAD	= 2, //CPU 访问方向做了优化，用于把数据上传给 GPU；**GPU 带宽不是最高**。
    D3D12_HEAP_TYPE_READBACK	= 3,
    D3D12_HEAP_TYPE_CUSTOM	= 4,
    D3D12_HEAP_TYPE_GPU_UPLOAD	= 5
} 	D3D12_HEAP_TYPE;


//heap properties
struct D3D12_HEAP_PROPERTIES
    {
    D3D12_HEAP_TYPE Type;
    D3D12_CPU_PAGE_PROPERTY CPUPageProperty;
    D3D12_MEMORY_POOL MemoryPoolPreference;
    UINT CreationNodeMask;
    UINT VisibleNodeMask;
    } 

CreateCommittedResource( 
      const D3D12_HEAP_PROPERTIES *pHeapProperties, //heap properties
      D3D12_HEAP_FLAGS HeapFlags,
      const D3D12_RESOURCE_DESC *pDesc,
      D3D12_RESOURCE_STATES InitialResourceState,
      const D3D12_CLEAR_VALUE *pOptimizedClearValue,
      REFIID riidResource,
      void **ppvResource) = 0;

```

## Descriptor Handle

## root signature

Every pipeline state incorporates a `root signature` that defines how shader registers are mapped to the descriptors in the bound descriptor heaps. `Resource binding` is a `two-stage` process: 
- shader register is first mapped to the descriptor in a descriptor heap as defined by the root signature. 
- The descriptor (which may be SRV, UAV, CBV or Sampler) then references the resource in GPU memory. The picture below illustrates simplified view of the D3D12 resource binding model.
<img src="https://img2024.cnblogs.com/blog/2317757/202605/2317757-20260514094233333-576842650.png">

Descriptor heaps that can be referenced by shaders through `descriptor tables`.


## Overview

 
 
<img src="https://img2024.cnblogs.com/blog/2317757/202605/2317757-20260514095108503-786043133.png">

<img src="https://img2024.cnblogs.com/blog/2317757/202606/2317757-20260625104230110-489094731.png">


 

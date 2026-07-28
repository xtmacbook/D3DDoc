# Resource & Descriptor


`Resource descriptors` and `descriptor heaps` are key concepts of a new resource binding model introduced in Direct3D12. A descriptor is a `small` block of data that fully describes an object to the `GPU`, in a GPU specific opaque format. 

## Descriptor

For GPU to be able to access descriptors in the heap, the heap must be `shader-visisble`. Only the first two heap types (CBV_SRV_UAV and SAMPLER) can be `shader visible`. RTV(Render Target views) and DSV (Depth Stencil Views)heaps are only `CPU-visible`. Index Buffer Views (`IBVs`), Vertex Buffer Views (`VBVs`), and Stream Output Views (`SOVs`) are passed directly to API methods, are do not have specific heap types.



The `size` of the CPU-only descriptor heap is only limited by the available `CPU memory`. The size of the shader-visible descriptor heap has more strict limitations. While CBV_SRV_UAV heap can hold as many as 1,000,000 descriptors or more, the maximum number of samplers in a shader-visible descriptor heap is only 2048 (see D3D12 Hardware Tiers on MSDN). As a result, not all `descriptor handles` can be stored in a shader-visible descriptor heap, and it is responsibility of D3D12 application to make sure that all descriptor handles required for rendering are in GPU-visible heaps. This article describes a descriptor heap management system implemented in Diligent Engine 2.0.


## Descriptor heap
Descriptor heap is essentially `an array` of descriptors.

所有的heaps都对 CPU可见.也可以对heap设置CPU访问的权限(write combined、write back等).

创建有些要求: CBV、UAV、和SRV可以在同一个heap.但是Samplers不能和CBV、UAV、SRV共享一个heap.所以一般有零个heap,一个是公用一个samplers用.

heap只能供CPU修改,GPU不能修改.



## Descriptor Handle

## root signature

Every pipeline state incorporates a `root signature` that defines how shader registers are mapped to the descriptors in the bound descriptor heaps. `Resource binding` is a `two-stage` process: 
- shader register is first mapped to the descriptor in a descriptor heap as defined by the root signature. 
- The descriptor (which may be SRV, UAV, CBV or Sampler) then references the resource in GPU memory. The picture below illustrates simplified view of the D3D12 resource binding model.
<img src="https://img2024.cnblogs.com/blog/2317757/202605/2317757-20260514094233333-576842650.png">

Descriptor heaps that can be referenced by shaders through `descriptor tables`.


## Overview

 
 
<img src="https://img2024.cnblogs.com/blog/2317757/202605/2317757-20260514095108503-786043133.png">
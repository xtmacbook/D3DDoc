
如果一个资源是buffer的话,那么他只有一个subresource,并且index为0
如果一个资源是texture(或者texture array),那么他的subresources会复杂些.


一些可以直接访问所有资源的API(例如:CopyResouce)
一些只是访问资源的一部分(ReadFromSubresource).
访问一部分资源的方法一般是使用一个view description(例如:D3D12_TEX2D_ARRAY_SRV structure)来定义资源的访问。

## Subresource indexing

To index a particular subresource, the mip levels are indexed first as each array entry is indexed.

<img src="https://img2024.cnblogs.com/blog/2317757/202607/2317757-20260728092606424-623722275.png"/>

下面是根据mipCount和arraySize来创建 D3D12_SUBRESOURCE_DATA数组
```cpp
std::unique_ptr<D3D12_SUBRESOURCE_DATA[]> initData(new (std::nothrow) D3D12_SUBRESOURCE_DATA[mipCount * arraySize]);	
```

读取dds文件内容来填充上面创建的D3D12_SUBRESOURCE_DATA数组

```cpp

size_t index = 0;
for (size_t j = 0; j < arraySize; j++)
{
	size_t w = width;
	size_t h = height;
	size_t d = depth;
	for (size_t i = 0; i < mipCount; i++)
	{
		GetSurfaceInfo(w,
			h,
			format,
			&NumBytes,
			&RowBytes,
			nullptr
			);

		if ((mipCount <= 1) || !maxsize || (w <= maxsize && h <= maxsize && d <= maxsize))
		{
			if (!twidth)
			{
				twidth = w;
				theight = h;
				tdepth = d;
			}

			assert(index < mipCount * arraySize);
			_Analysis_assume_(index < mipCount * arraySize);
			initData[index]./*pSysMem*/pData = (const void*)pSrcBits;
			initData[index]./*SysMemPitch*/RowPitch = static_cast<UINT>(RowBytes);
			initData[index]./*SysMemSlicePitch*/SlicePitch = static_cast<UINT>(NumBytes);
			++index;
		}
		else if (!j)
		{
			// Count number of skipped mipmaps (first item only)
			++skipMip;
		}

		if (pSrcBits + (NumBytes*d) > pEndBits)
		{
			return HRESULT_FROM_WIN32(ERROR_HANDLE_EOF);
		}

		pSrcBits += NumBytes * d;

		w = w >> 1;
		h = h >> 1;
		d = d >> 1;
		if (w == 0)
		{
			w = 1;
		}
		if (h == 0)
		{
			h = 1;
		}
		if (d == 0)
		{
			d = 1;
		}
	}
}

```

## Mip slice
A mip slice includes one mipmap level for every texture in an array, as shown in the following image.

<img src="https://img2024.cnblogs.com/blog/2317757/202607/2317757-20260728092649842-990224823.png"/>

## Array slice
Given an array of textures, each texture with mipmaps, an array slice includes one texture and all of its mip levels, as shown in the following image.

<img src="https://img2024.cnblogs.com/blog/2317757/202607/2317757-20260728092749639-1226784847.png"/>

## TEXTURE 资源创建
 一般是创建个D3D12_HEAP_TYPE_DEFAULT,然后是创建个upload(D3D12_HEAP_TYPE_UPLOAD)资源,通过upload将其上传到GPU.如下代码

 ```cpp

D3D12_RESOURCE_DESC texDesc;
ZeroMemory(&texDesc, sizeof(D3D12_RESOURCE_DESC));
...
texDesc.DepthOrArraySize = (depth > 1) ? (uint16_t)depth : (uint16_t)arraySize;
texDesc.MipLevels = (uint16_t)mipCount;
...

hr = device->CreateCommittedResource(
	&CD3DX12_HEAP_PROPERTIES(D3D12_HEAP_TYPE_DEFAULT),
	D3D12_HEAP_FLAG_NONE,
	&texDesc,
	D3D12_RESOURCE_STATE_COMMON,
	nullptr,
	IID_PPV_ARGS(&texture)
	);
 
  const UINT num2DSubresources = texDesc.DepthOrArraySize * texDesc.MipLevels;
   const UINT64 uploadBufferSize = GetRequiredIntermediateSize(texture.Get(), 0, num2DSubresources);

 hr = device->CreateCommittedResource(
		&CD3DX12_HEAP_PROPERTIES(D3D12_HEAP_TYPE_UPLOAD),
		D3D12_HEAP_FLAG_NONE,
		&CD3DX12_RESOURCE_DESC::Buffer(uploadBufferSize),
		D3D12_RESOURCE_STATE_GENERIC_READ,
		nullptr,
		IID_PPV_ARGS(&textureUploadHeap));

 ```

注意上面代码中的`texDesc.DepthOrArraySize`和`num2DSubresources`

## TEXTURE 资源上传到GPU

1.  首先看结构体:D3D12_TEXTURE_COPY_LOCATION 
```cpp
typedef struct D3D12_TEXTURE_COPY_LOCATION {
  ID3D12Resource          *pResource;
  D3D12_TEXTURE_COPY_TYPE Type;
  union {
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT PlacedFootprint;
    UINT                               SubresourceIndex;
  };
} D3D12_TEXTURE_COPY_LOCATION;
```

这个结构体主要是用来描述纹理资源拷贝的位置信息.
其中主要是两种方式进行拷贝:  subresource of a texture和 a description of a texture layout(使用footprint) which can be applied to a `buffer`.

上面那个texture到gpu是使用了: Upload Buffer → GPU Texture,所以这个时候使用texture layout (footprint)进行传递.
```cpp

// Heap-allocating UpdateSubresources implementation
inline UINT64 UpdateSubresources( 
    _In_ ID3D12GraphicsCommandList* pCmdList,
    _In_ ID3D12Resource* pDestinationResource,
    _In_ ID3D12Resource* pIntermediate,
    UINT64 IntermediateOffset,
    _In_range_(0,D3D12_REQ_SUBRESOURCES) UINT FirstSubresource,
    _In_range_(0,D3D12_REQ_SUBRESOURCES-FirstSubresource) UINT NumSubresources,
    _In_reads_(NumSubresources) D3D12_SUBRESOURCE_DATA* pSrcData)
{
    UINT64 RequiredSize = 0;
    UINT64 MemToAlloc = static_cast<UINT64>(sizeof(D3D12_PLACED_SUBRESOURCE_FOOTPRINT) + sizeof(UINT) + sizeof(UINT64)) * NumSubresources;
    if (MemToAlloc > SIZE_MAX)
    {
       return 0;
    }
    void* pMem = HeapAlloc(GetProcessHeap(), 0, static_cast<SIZE_T>(MemToAlloc));
    if (pMem == NULL)
    {
       return 0;
    }
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT* pLayouts = reinterpret_cast<D3D12_PLACED_SUBRESOURCE_FOOTPRINT*>(pMem);
    UINT64* pRowSizesInBytes = reinterpret_cast<UINT64*>(pLayouts + NumSubresources);
    UINT* pNumRows = reinterpret_cast<UINT*>(pRowSizesInBytes + NumSubresources);
    
    D3D12_RESOURCE_DESC Desc = pDestinationResource->GetDesc();
    ID3D12Device* pDevice;
    pDestinationResource->GetDevice(__uuidof(*pDevice), reinterpret_cast<void**>(&pDevice));
    pDevice->GetCopyableFootprints(&Desc, FirstSubresource, NumSubresources, IntermediateOffset, pLayouts, pNumRows, pRowSizesInBytes, &RequiredSize);
    pDevice->Release();
    
    UINT64 Result = UpdateSubresources(pCmdList, pDestinationResource, pIntermediate, FirstSubresource, NumSubresources, RequiredSize, pLayouts, pNumRows, pRowSizesInBytes, pSrcData);
    HeapFree(GetProcessHeap(), 0, pMem);
    return Result;
}

```

2. 其中创建MemToAlloc的目的是让GetCopyableFootprints函数来填充这里面的值.就是获取texture layout (footpriint)
   
3. 拷贝数据:
```cpp
BYTE* pData;
HRESULT hr = pIntermediate->Map(0, NULL, reinterpret_cast<void**>(&pData));
if (FAILED(hr))
{
    return 0;
}

for (UINT i = 0; i < NumSubresources; ++i)
{
    if (pRowSizesInBytes[i] > (SIZE_T)-1) return 0;
    D3D12_MEMCPY_DEST DestData = { pData + pLayouts[i].Offset, pLayouts[i].Footprint.RowPitch, pLayouts[i].Footprint.RowPitch * pNumRows[i] };
    MemcpySubresource(&DestData, &pSrcData[i], (SIZE_T)pRowSizesInBytes[i], pNumRows[i], pLayouts[i].Footprint.Depth);
}
pIntermediate->Unmap(0, NULL);

if (DestinationDesc.Dimension == D3D12_RESOURCE_DIMENSION_BUFFER)
{
    CD3DX12_BOX SrcBox( UINT( pLayouts[0].Offset ), UINT( pLayouts[0].Offset + pLayouts[0].Footprint.Width ) );
    pCmdList->CopyBufferRegion(
        pDestinationResource, 0, pIntermediate, pLayouts[0].Offset, pLayouts[0].Footprint.Width);
}
else
{
    for (UINT i = 0; i < NumSubresources; ++i)
    {
        CD3DX12_TEXTURE_COPY_LOCATION Dst(pDestinationResource, i + FirstSubresource);
        CD3DX12_TEXTURE_COPY_LOCATION Src(pIntermediate, pLayouts[i]);
        pCmdList->CopyTextureRegion(&Dst, 0, 0, 0, &Src, nullptr);
    }
}
```
先是cpu数据到upload，然后是upload到(GPU)texture
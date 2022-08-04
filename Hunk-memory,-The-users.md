# Hunk memory users

## Renderer

R_Init
```cpp
	ptr = (byte*)ri.Hunk_Alloc( sizeof( *backEndData ) + sizeof(srfPoly_t) * max_polys + sizeof(polyVert_t) * max_polyverts, h_low);
```

R_CreateImage2 from R_Init
```cpp
	image = tr.images[tr.numImages] = (image_t*)ri.Hunk_Alloc( sizeof( image_t ), h_low );
```

R_CreateImage2 from UI_Init, AssetCache
```cpp
    uiInfo.uiDC.Assets.gradientBar = re->RegisterShaderNoMip(ASSET_GRADIENTBAR);
```

R_GeneratePermanentShader from UI_Init
```cpp
	newShader = (shader_t*)ri.Hunk_Alloc( sizeof( shader_t ), h_low );
```

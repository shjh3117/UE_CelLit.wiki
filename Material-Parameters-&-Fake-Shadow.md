## Material Parameters

### Cloth Shading Model

- **Opacity**  
In Unreal Engine's Subsurface model, lowering the *Opacity* value disables cast shadows. Since cast shadows also include self-shadowing, reducing this value is necessary when you want to suppress self-shadows. However, setting it too low may also remove normal cast shadows, so caution is advised. This parameter is generally not needed in standard two-tone shading.

- **Tone & ShadowBias**  
![ShadowBias & Tone](https://github.com/user-attachments/assets/2fe64b81-d9cc-46e7-8630-ebc3c7dc5bfb)  
The *Tone* parameter determines how many discrete bands are used when evaluating `CastShadow * NormalShadow`. The *ShadowBias* parameter applies a simple offset to the resulting banded values.  
These settings were originally intended for multi-tone shading; however, due to self-shadowing artifacts, the use of multi-tone shading is not recommended.  
By adjusting *Tone*, *ShadowBias*, and *Opacity*, various visual styles can be achieved.

- **Specular, Metallic, Roughness**  
These parameters behave the same as in Unreal Engine's standard PBR system. An additional parameter is provided to enable discrete control over specular highlights.

- **Highlight Threshold**  
Defines the brightness threshold at which specular highlights begin to appear.

- **ShadowZOffset**  
This is a built-in Unreal Engine material feature. It offsets the shadow caster's position toward or away from the object during the shadow map rendering pass. This can help adjust unwanted self-shadowing.

- **ZOffset**  
Also a built-in Unreal Engine material feature. This shifts the rendered geometry closer to the camera, which is useful when rendering eyebrows or other overlays on top of hair meshes.

- **Flag1**  
This corresponds to the highest bit of `GBuffer.CustomData.z`. It is used in this project for the outline post-process material, but if you are not using that post-process, this bit is freely available for other purposes.

---

### Preintegrated Skin Shading Model

- **Opacity**  
For meshes approximately the size of a human face, setting *Opacity* to around **0.25** prevents self-shadowing within the effective coverage range of the facial shadow map.

- **Specular, Metallic, Roughness**  
These parameters behave the same as in Unreal Engine's standard PBR system.

- **FaceShadowTex**  
Please refer to [sdf_shadow_threshold_map](https://github.com/akasaki1211/sdf_shadow_threshold_map).  
This project uses two facial shadow maps to resolve lighting around the jawline—one for light coming from above, and one for light coming from below. Although terminology may differ in various parts of the project (*FaceShadowTex*, *FacialShadowMap*, and *sdf_shadow_threshold_map*), they all refer to the same concept.

- **Note**  
Due to buffer limitations, the incoming light direction is heavily quantized. This may make achieving precise shading more difficult in certain cases.

---

### Fake Shadow

The fake hair shadow is rendered by slightly offsetting a captured image of the hair mesh downward in the following frame, using the `PP_CelPost_CaptureHair` material.  
The ambient occlusion (AO) buffer is used for this purpose. If the *maximum value* of the AO map is kept below **0.99**, the AO functionality should remain unaffected, with only minor visual differences.  
Hair mesh capture is performed using the custom stencil buffer. The demo assumes the stencil index is set to **1 for hair** and **2 for skin**.  
For further details, please refer to the demo level included in the plugin.

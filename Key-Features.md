## Key Features

- **Discrete shading based on both direct and indirect lighting (Lumen)**  
![Discrete shading based on both direct and indirect lighting](https://github.com/user-attachments/assets/d93cbfd2-6393-4165-b5d2-03f37d9d795b)  
For the synthesis of indirect lighting via Lumen, we have simply divided the results into discrete intervals. Due to the inherent noise, the output is passed through a Gaussian kernel. Please note that any modifications in this part must be made in HLSL.

- **Compatible with UE5's PBR**  
![Compatible with UE5's PBR](https://github.com/user-attachments/assets/d86cb5d8-84e4-4a40-9272-2f369359e1f7)  
Since only the CustomData buffer (D) in the GBuffer is modified, UE5's built-in PBR pipeline remains functional — regardless of the visual outcome.

- **Specialized features for facial shading**  
  - **Directional shadow map & reduction of self-shadowing artifacts**  
<p>
  <img src="https://github.com/user-attachments/assets/431dce3e-223b-4020-a167-79e47b60366f" width="45%" />
  <img src="https://github.com/user-attachments/assets/8d45bed4-11c2-4d92-9657-447f69e884ec" width="45%" />
</p>  
A separate shadow map is required. This plugin includes default shadow maps optimized for VRoid models. Two maps are necessary — one for top-down lighting and another for bottom-up lighting scenarios.

  - **Fake Hair Shadow (using custom stencil buffer and scene capture)**  
![Screenshot 2025-06-14 213520](https://github.com/user-attachments/assets/7666c919-2f18-4045-a6ae-85f0d5874a68)  
Due to limited buffer availability, the AO (Ambient Occlusion) buffer was repurposed. However, by setting the minimum AO map value to above 0.01, the buffer can be reused without issues. The impact on accuracy is not yet fully understood.

- **A simple post-process material for outlining is provided**  
This outline effect is based on depth and includes a few enhancements. However, since it is largely independent of internal rendering, we recommend replacing it with a more robust material if needed.

## Key Features

- **Discrete shading based on both direct and indirect lighting (Lumen)**  
![Discrete shading based on both direct and indirect lighting](https://github.com/user-attachments/assets/d93cbfd2-6393-4165-b5d2-03f37d9d795b)  
For the synthesis of indirect lighting via Lumen, results are divided into discrete intervals. Due to strong noise, the output is passed through a Gaussian kernel. Modifications should be made in HLSL.

- **Compatible with UE5's PBR**  
![Compatible with UE5's PBR](https://github.com/user-attachments/assets/d86cb5d8-84e4-4a40-9272-2f369359e1f7)  
Only the CustomData buffer (D) in the GBuffer is modified, so UE5’s PBR remains functional regardless of the visual outcome.

- **Specialized features for facial shading**

  - **Directional shadow map & self-shadowing reduction**  
![Directional shadow map](https://github.com/user-attachments/assets/431dce3e-223b-4020-a167-79e47b60366f)  
![Self-shadowing reduction](https://github.com/user-attachments/assets/8d45bed4-11c2-4d92-9657-447f69e884ec)  
Separate shadow maps are required. The plugin includes default shadow maps for VRoid models. Two are needed: one for top lighting, one for bottom lighting.

  - **Fake Hair Shadow (using custom stencil buffer and scene capture)**  
![Fake Hair Shadow](https://github.com/user-attachments/assets/7666c919-2f18-4045-a6ae-85f0d5874a68)  
Due to limited buffer availability, the AO buffer was reused. If the AO map’s minimum value is set above 0.01, it works without issue. Accuracy may vary.

- **A simple post-process material for outlining is provided**  
The outline is generated using depth and includes basic enhancements. Since it’s not related to internal rendering, you may consider replacing it with a higher-quality material.

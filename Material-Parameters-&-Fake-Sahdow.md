## Material Parameters

- Cloth Shading Model
  - Opacity
UE의 Subsurface경우, Opacity를 낮추면 Cast Shadow를 드리우지 않습니다. Cast Shadow에는 Self Shadow가 포함되어 있기에 Self Shadow를 억제 할 필요가 있다면 값을 낮추어야 하나, 너무 낮추면 일반적인 Cast Shadow까지 제거되므로 주의가 필요합니다. 일반적인 2-tone shading의 경우 필요 없는 내용입니다.

  - Tone & ShadowBias
![ShadowBias & Tone](https://github.com/user-attachments/assets/2fe64b81-d9cc-46e7-8630-ebc3c7dc5bfb)
Tone은 CastShadow*NormalShadow를 몇 개의 값으로 나눌지에 대한 값이고, ShadowBias는 그렇게 나누어진 값에 단순 offset을 가감하는 값입니다.
Multi-tone shading을 위해 제작하였으나, Self Shadow 이슈가 있어 Multi-tone의 사용은 추천하지 않습니다.
Tone, ShadowBias, Opacity 이들의 값을 적절히 수정하면 다음과 같은 표현이 가능합니다.

  - Specular, Metallic, Roughness
UE의 PBR과 같습니다. Specular의 경우 이산적인 표현을 위해 다음 파라미터를 추가하였습니다.

  - Highlight Treshold
Specualr의 하이라이의 어느 밝기부터 표현하는지에 대한 값입니다.

  - ShaodwZOffset
UE 머테리얼 노드에서 지원하는 기능입니다. 렌더링 패스서 쉐도우 맵을 그릴 시, 실제 위치에서 좀더 가까이, 혹은 멀리 물체를 둡니다. Self Shadow의 조정이 필요할시 수정하면 됩니다.

  - ZOffet
UE 모테리얼 노드에서 지원하는 기능입니다. 실제 위치보다 카메라 쪽으로 더 잘 보이게 합니다. 이는 눈썹 같은 것을 머리카락 위에 표현해야 할 시 유용합니다.

  - Flag1
GBuffer.CustomData.z의 상위 1비트 입니다. 본 프로젝트의 경우 아웃라인 포스트프로세스서 사용하나, 해당 포스트프로세스를 사용하지 않을 경우 자유롭게 사용 가능합니다.

- Preintergrated Skin Shading Model
  - Opacity
얼굴 정도 크기의 메시일 경우, Opacity를 0.25로 설정하면, 일반적인 Facial Shadow Map의 커버 범위에서, Self Shadow가 나타나지 않습니다.

  - FaceShadowTex
[sdf_shadow_threshold_map](https://github.com/akasaki1211/sdf_shadow_threshold_map)을 참고하시기 바랍니다.
본 프로젝트는 턱 선의 라이팅을 해결하기 위해, 광원이 위에 있을 경우와 아래 있을 경우를 나누어, 총 2개의 FacialShadowMap이 필요합니다. 용어를 일치시키지 못하였는데, FaceSahdwoTex, FaccialShaowMap, sdf_shadow_treshold_map 다 같은 의미로 사용하였습니다.

  - 주의사항
버퍼의 부족으로 광원의 입사 방향이 매우 양자화되어있습니다. 때문에 원하는 표현이 어려울 수 있습니다.

- Fake Shadow
PP_CelPost_CaptureHair를 통해 캡처한 hair mesh를 다음 프레임에 살짝 아래에 그려줍니다. AO버퍼를 이용하였으나, AO맵의 최댓값을 제한한다면 이용하는데 있어서 미세한 차이 정도만 있으리라 예상됩니다. Hair mesh의 캡처는 Custom Stencil을 이용하였으며, Hair는 1번, Skin은 2번으로 설정하였을 때 작동합니다.

자세한 내용은 플러그인의 Demo level에서 확인가능합니다.
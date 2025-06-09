28 Mar 2020<br><br>
![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*2tEinOcDv2T4GiyDZfxPhA.png)<br><br>
<br>
SuperGlue는 크게 Attentional Graph Neural Network와 optimal matching layer로 구성<br><br>
- Attentional GNN의 keypoint encoder는 추출된 두 이미지의 keypoint poisitions **p**와 visual descriptors **d**를 받아서 하나의 벡터로 만듬. 그리고 self와 cross-attention을 번갈아 L번 쓰면서 더 강력한 representation **f**로 만듬. context 집계, keypoint의 기하학적 배치와 외형 정보를 동시에 고려.<br><br>
- Optimal matching layer는 M by N 크기의 score matrix, 두 이미지의 특징점간 유사도 행렬을 만드는데 dustbin과 함께 만듬. dustbin score는 매칭되지 않는 keypoint(짝이 없는 점)를 처리하기 위해 추가한 것인데, occlusion, noise, 검출실패 등의 이슈가 있는 것들을 dustbin 에 할당. 그리하여 (M+1) by (N+1) 사이즈가 된다. 그리고 T번 동안 Sinkhorn algorithm을 사용해 optimal partial assignment를 찾음<br><br>


# SfM: Structure-from-Motion
여러장의 2차원 이미지를 이용해 3차원 구조(structure)와 카메라의 움직임(motion)을 동시에 추정하는 비전 기술, 즉 서로 다른 시점에서 촬영된 이미지들로부터 3D 공간상의 물체 구조와 각 이미지가 찍힌 카메라의 위치 및 방향을 복원하는 방법<br><br>
### 주요 과정
   1) Feature extraction: 각 이미지에서 SIFT, ORB 등과 같은 local feature point를 추출<br>
   2) Feature matching: 여러 이미지간에 같은 물체의 동일한 점이 어디에 있는지 매칭<br>
   3) Geometric verification: 매칭된 점들이 실제로 동일한 3D 포인트에 대응하는지, Epipolar geometry 등을 이용, 검증<br>
   4) Incremental reconstruction: 두 장의 이미지를 시작으로, 점진적으로 3D 포인트와 카메라 파라미터(내부/외부)를 추정, 새로운 이미지를 하나씩 추가해가며 전체 3D 구조 완성<br>
   5) Bundle adjustment: 전체 카메라 파라미터와 3D 포인트를 동시에 최적화해서 오차를 최소화<br><br>

### SfM의 입력과 출력
   __INPUT__: 여러 장의 겹치는 3D 이미지 (일반적으로 단일 카메라 또는 여러 카메라)<br>
   __OUTPUT__: 3D 포인트 클라우드(물체의 3D 위치 정보)<br><br>

### SfM과 SLAM의 차이
   1) SfM은 주로 오프라인에서 여러 각도서 촬영된 이미지를, 한 번에 입력받아 3D 구조 복원에 집중<br>
   2) SLAM은 실시간으로 센서(주로 카메라)에서 들어오는 데이터를 순차적으로 처리, 자기 위치 추정과 동시에 지도 작성, 실시간성(online)과 위치 추정에 더 중점<br><br>

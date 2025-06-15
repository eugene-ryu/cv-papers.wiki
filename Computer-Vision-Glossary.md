SLAM은 크게 Frontend, Backend로 나눔. Frontend는 다른 말로 Visual Odometry(VO)라고도 함<br>
위키피디아에서 VO 설명을 보면 'In robotics and computer vision, visual odometry is the process of determining the position and orientation of a robot by analyzing the associated camera images'라고 함. 이러한 VO 알고리즘들은 예측 방법에 따라 Feature method, Direct method의 두 가지로 나뉨<br>
특징점들은 일반적인 SLAM에서는 Landmark라고 부르며, 이미지만을 사용하는 Visual SLAM(VSLAM)에서는 feature라고 칭하기도 함<br><br>
Edge(선)와 Block(면)은 3D 세상에서 회전과 이동이 발생할 경우 2D 세상에 완전히 반영되지 않는다 - 차원이 축소되기 때문에. 하지만 corner(점)은 상대적으로 왜곡이 적음. 그래서 이미지의 feature로 corner를 선정했지 않았을까 생각이 듬<br><br>

# Pinhole Camera Model
![](https://docs.nvidia.com/vpi/pinhole_camera.svg)
<br><br><br><br><br>

# Camera Calibration Resources
https://darkpgmr.tistory.com/32
<br><br><br><br><br>

# PnP: Perspective-n-Point
3차원 공간상의 점(3D points)들과 이 점들이 2차원 이미지에 투영된 위치(2D points)가 주어졌을 때, 카메라의 위치와 방향(즉, 카메라의 포즈)를 추정하는 문제 또는 알고리즘을 말함<br>
   1) input: 월드 좌표계에서의 3D 점들 (N개), 해당 점들이 이미지에서 관측된 2D 위치들<br>
   2) output: 카메라의 위치(translation)와 방향(rotation), 즉 pose를 계산<br>

<br><br><br><br><br>

# DLT: Direct Linear Transform
최소 6쌍의 점이 필요, 선형적으로 pose를 계산하는 방법<br>
<br><br><br><br><br>
# EPnP??
# UPnP??
# FOV: Field of View

# World Coordinate System
월드 좌표계, 문제에 따라서 우리가 임의로 잡아서 쓰는 좌표계, 단위(unit)도 meter든 centimeter든 무관함, 다만 protocol(약속)이기 때문에 그 문제 내에서만큼은 변하지 않음. P=(X,Y,Z)<br><br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F2364604951EF9E4819)
<br><br><br><br><br>

# Camera Coordinate System
카메라를 기준으로 한 좌표계, 카메라의 초점(렌즈의 중심)을 원점, 카메라의 정면 광학축 방향을 Z축, 카메라 아래쪽 방향은 Y, 오른쪽 방향은 X축으로 잡는다. 기호는 월드좌표계와 구분하기 위해 아래첨자 c를 사용, P_c = (X_c, Y_c, Z_c)<br><br> 
<br><br><br><br><br>

# Pixel Image Coordinate System
영상좌표계(Image Coordinate System)라고도 함. 우리가 실제 눈으로 보는 영상에 대한 좌표계. 이는 우리가 실제 눈으로 보는 영상에 대한 좌표계로 위의 그림에서처럼 이미지의 left-top 모서리를 원점, 오른쪽 방향을 X축 증가방향, 아래쪽 방향을 y축 증가방향으로 함. 글고 픽셀 좌표계의 x축, y축에 의해 결정되는 평면을 image plane으로 부름. P_img=(x, y)<br><br>
<br><br><br><br><br>

# Normalized Image Coordinate System
정규 좌표계, 가상의 좌표계인데 카메라의 intrinsic parameter의 영향을 제거한 이미지 좌표계. 
<br><br><br><br><br>

# ORB: Oriented FAST and Rotated BRIEF
이미지에서 keypoint를 빠르고 효율적으로 검출, 이 keypoint를 설명하는 descriptor를 생성하는 알고리즘, SIFT, SURF와 같은 기존의 keypoint algorithm 대비 계산량이 적음. 실시간 응용(e.g. SLAM, 객체 인식)에 적합하도록 설계됨<br><bR>
### 구성요소
   1) FAST(Features from Accelerated Segment Test): 특징점(코너) 검출기<br>
   2) BRIEF (Binary Robust Independent Elementary Features): 특징점 기술자<br>
이 두 알고리즘 각각의 약점을 보완해서 발전시킨게 ORB<br><br>

### 주요 과정
   1) Keypoint Detection<br>
     1-1) FAST를 사용, 이미지에서 코너 특징점 빠르게 검출. 그러나 방향(orientation) 정보를 미제공, 가장자리에도 민감하게 반응하는 단점. 이를 보완하려 Harris corner response(해리스 코너 응답)를 적용, 상위 N개의 강한 특징점만 선택<br>
     1-2) 이미지 피라미드를 이용, 여러 크기(scale)에서 특징점을 추출, 크기 변화(scale invariant)에 강인하게 만듬<br>
     1-3) 각 특징점 주변의 픽셀 강도 분포로부터 moment(모멘트)를 계산, 특징점의 orientation을 할당. 이를 통해 scale invariant 확보<br><br>
   2) Descriptor Generation<br>
     2-1) BRIEF 알고리즘으로 주변의 pixel pair(픽셀 쌍) 비교, binary vector(binary descriptor, e.g. 128bit, ORB에서는 256bit)를 만듬<br>
     2-2) BRIEF의 단점을 개선한 방식 <br>
        - rotation invariant(회전 불변성): 특징점 방향에 따라 pixel pair의 위치를 회전시켜 비교 (즉, 방향 정보를 반영한 rBRIEF - Rotated BRIEF 사용, rBRIEF는 회전에 대한 30개의 값을 저장하는 Look Up Table(LUT) 사용)<br>
        - 분산과 상관성 개선: pixel pair를 선택할 때, 분산이 크고 상관성이 적은 쌍을 선택해 더 분별력 있는 기술자를 만듬<br><br>

### ORB의 주요 특징 및 장점
   - 속도: SIFT, SURF 대비 매우 빠름. 실시간 처리에 적합<br>
   - 회전 및 크기 불변성: 방향 및 스케일 정보를 반영하여, 다양한 변환에도 강건<br>
   - 이진 기술자: 연산이 간단, 메모리 사용량 적음<br>
   - 실용성: OpenCV 등 다양한 라이브러리에서 기본 제공<br><br>

### ORB 특징점 매칭
   - ORB로 추출된 기술자는 Hamming distance로 빠르게 비교 가능<br>
   - 특징점 매칭 시, NNDR(Nearest Neighbor Distance Ratio) 등 기준을 적용해 좋은 매칭만 선별 가능<br><br>
<br><br><br><br><br>

# 3DGS: 3D Gaussian Splatting
3차원 공간에 존재하는 수많은 점들을 Gaussian Distribution으로 표현해서, 3D 장면을 효과적으로 재구성하고 렌더링하는 3D 재구성 기법. 3D 공간 내의 각 점을 타원체 형태의 3D 가우시안(평균, 공분산 등 파라미터 포함)으로 모델링. 각 가우시안은 위치, 크기, 회전, 색상, 투명도(불투명도) 등의 정보를 보유. 이 가우시안들은 카메라 시점에서 2D 이미지 평면으로 투영, 여러 가우시안이 겹치면서 최종 이미지를 만듬. 렌더링 과정은 Rasterization(래스터화) 기반으로, 기존 NeRF(Neural Radiance Fields)보다 훨씬 빠른 실시간 렌더링 가능<br>
### 주요 특징 및 장점
   - 실시간(100fps 이상) 고품질 3D 랜더링 가능<br>
   - 명시적 파라미터(위치, 크기 등)로 장면을 직관적으로 수정하거나 조작 가능<br>
   - 병렬처리와 효율적 연산 가능, 대규모 장면도 빠르게 처리<br>
   - 기존 NeRF 대비 학습 및 랜더링 속도가 매우 빠름<br>
   - 다양한 조명, 복잡한 geomery, 동적 장면 등 다양한 환경에서 활용 가능<br><bR>

<br><br><br><br><br>

# RGB-D fusion
컬러 이미지(RGB)와 깊이 정보(Depth, D)를 결합해 더 풍부하고 정확한 3D 인식이나 장면 해석을 가능하게 하는 기술<br>
### 핵심 개념
   - RGB 이미지는 사물의 색상, 질감 등 시각적 정보 제공<br>
   - Depth 이미지는 각 픽셀의 카메라로부터의 거리를 나타냄, 장면의 3차원 구조 정보 제공<br>
   - 이 두 정보를 효과적으로 fusion(결합)하여, 단점을 보완, 장점을 극대화<br><br>
### 퓨전 방식
    1) 두 데이터(RGB, Depth)를 각각 별도의 네트워크(encoder 등)에서 처리한 뒤, 중간 또는 마지막 단계에서 feature를 합침<br>
    2) 채널별 어텐션, element-wise 덧셈, concatenation, cross attention 등 다양한 기법 사용<br>
    3) RGB와 Depth 특징을 중간중간 서로 전달하거나 최종적으로 합쳐서 3D 인식 성능을 높임<br><br>
<br><br><br><br><br>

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
<br><br><br><br><br>

# Low-Pass Filter: LPF
높은 주파수의 noise를 삭제하는 것으로 이미지를 smoothing<br>
<br><br><br><br><br>

# High-Pass Filter: HPF
높은 주파수를 boosting하는 것으로 엣지와 세부사항을 강조<br>
<br><br><br><br><br>

# Band-Pass Filter (BPF) with DoG
더 향상된 feature detection을 위해서 특정 주파수 성분을 추출함<br>
<br><br><br><br><br>

# Notch Filter
특정 주파수를 타겟팅하는 것으로, 이미지로부터 주기적인 noise를 제거<br>
<br><br><br><br><br>

# Image Restoration (Inverse Filtering)
결과값들과 비교해서 번진 이미지들을 복원함<br>
<br><br><br><br><br>

# Wiener Filter
adaptive filtering을 통한 이미지 denoising과 복원<br>
<br><br><br><br><br>

# Fast Fourier Transform: FFT
복잡한 영상이나 신호 데이터를 빠르게 주파수 성분으로 분해<br>
<br><br><br><br><br>

# Fourier Transform
푸리에 변환, 임의의 신호(e.g. 이미지, 음성 등)를 다양한 주파수를 가진 주기함수(cosine, sine)의 합으로 분해하는 수학적 방법. 즉, 시간 또는 공간의 영역의 신호를 주파수로 변환함<br>
<br><br><br><br><br>

# Discrete Fourier Transform
이산 푸리에 변환, discrete한 신호에 대해서 푸리에 변환을 적용함<br>
<br><br><br><br><br>

# Denoising with FFT
noise를 저감하기 위해서 주파수 스펙트럼을 분석하고 필터링 함<br>
<br><br><br><br><br>

# Inverse Fast Fourier Transform: IFFT
주파수 데이터를 시간 또는 공간 영역의 신호로 바꿔줌<br>
<br><br><br><br><br>

# Reconstructing the Image
필터링된 스펙트럼으로부터 최종 이미지를 향상된 퀄리티로 재건<br>
<br><br><br><br><br>

# Signal-to-Noise Ratio
신호 대비 잡음비, 원하는 신호 대비 원하지 않는 잡음 간의 비율을 나타냄, 쉽게 말해서 이미지나 비디오 데이터에서 유용한 정보가 배경 잡음에 비해 얼마나 뚜렷하게 구별되는지를 수치로 표현한 것 
<br>
Higher SNR = Clearer image<br>
Lower SNR = More noise<br>
<br><br><br><br><br>
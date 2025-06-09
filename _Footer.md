### Sinkhorn algorithm
엔트로피 정규화(Entropic Regularization)를 적용한 Optimal Transport(OT) 문제를 빠르고 효율적으로 푸는 반복적 최적화 방법. Matrix scaling이 본 알고리즘의 핵심 과정<br>
  1) 초기 행렬 K 준비<br>
  2) 두 개의 대각행렬(diagonal matrix) D1, D2를 찾아 D1KD2의 행 합과 열 합이 각각 주어진 분포 p,q와 같아지도록 반복 스케일링<br>
  ㄴ 행 합이 p가 되도록 각 행을 스케일링 (즉, 각 행을 p와 현재 행 합의 비율만큼 곱함)<br>
  ㄴ 열 합이 q가 되도록 각 열을 스케일링 (즉, 각 열을 q와 현재 열 합의 비율만큼 곱함)<br>
  ㄴ 이 과정을 원하는 정확도가 나올때까지 반복<br><bR>

이 과정을 통해 K는 최종적으로 doubly stochastic matrix(각 행과 열의 합이 1인 행렬) 또는 원하는 행/열 합을 갖는 행렬로 변환<br><br>

- Optimal Transport(OT, 최적수송) 문제 등에서 행렬이 두 분포(e.g. 두 이미지의 특징점 분포 등)를 동시에 만족하는 확률적 매핑(transport plan)이 되기 위해 필요<br>
# R 패키지 성능 개선 모음

[English](README.md)

R 패키지 10개에서 병목을 찾아 수정하고, 같은 입력으로 각 패키지의 원본과 수정본을 비교했습니다. [포크 목록](#포크-목록)에서 작업 브랜치와 검증 결과를 볼 수 있습니다. `packages/`의 Git 서브모듈은 검증 결과를 문서화한 커밋을 가리킵니다.

## 포크 목록

| 패키지 | 변경 대상 | 큰 입력에서의 대표 결과 | 작업 브랜치 |
|---|---|---:|---|
| [vegan](https://github.com/ACORN0415/vegan) | Bray–Curtis 거리 | CUDA 7.98배 | `bray-cpu-cuda` |
| [e1071](https://github.com/ACORN0415/e1071) | Naive Bayes 확률 예측 | 68.16배 | `naive-bayes-batch` |
| [irr](https://github.com/ACORN0415/irr) | Krippendorff’s alpha | 288.31배 | `kripp-alpha-native` |
| [Hmisc](https://github.com/ACORN0415/Hmisc) | Spearman 상관 | 5.90배 | `rcorr-openmp` |
| [energy](https://github.com/ACORN0415/energy) | 거리 공분산 순열 검정 | CPU 2.33배 | `dcov-openmp-cuda-probe` |
| [randomForest](https://github.com/ACORN0415/randomForest) | 수치형 회귀 예측 | 5.67배 | `regression-predict-openmp` |
| [cluster](https://github.com/ACORN0415/cluster) | 실루엣 점수 | 8스레드에서 22% 느림 | `silhouette-openmp-experiment` |
| [FNN](https://github.com/ACORN0415/FNN) | kd-tree 최근접 이웃 | 6.29배 | `kd-query-openmp` |
| [dtw](https://github.com/ACORN0415/dtw) | 여러 시계열 쌍의 DTW | 2.32배 | `dtwdist-parallel` |
| [psych](https://github.com/ACORN0415/psych) | 상관계수 신뢰구간 | 23.54배 | `corr-test-ci-labels` |

가속률은 같은 입력의 **원본 1스레드 중앙값 ÷ 수정본 중앙값**입니다. CPU 병렬 경로는 8스레드, dtw는 R 프로세스 8개를 사용했습니다. e1071, irr, psych는 수정본도 1스레드입니다.

## 패키지별 변경 방식

### vegan · Bray–Curtis

- 기존 R 전처리와 packed `dist` 구성을 유지하고, 유한한 비음수 수치형 밀집 행렬에 FP64 가속 경로를 추가했습니다.
- CPU는 거리 쌍을 독립적인 OpenMP 작업으로 나눕니다. CUDA는 거리 쌍을 장치에서 계산하고 타일 단위로 호스트에 복사합니다. 기본 백엔드는 원본이며 R 옵션으로 CPU 또는 GPU를 선택합니다.
- 4,500 × 96 입력에서 원본 1,462.4ms, OpenMP 419.5ms, CUDA 183.2ms였습니다. 20행의 실제 `dune`에서는 원본 0.154ms, GPU 1.345ms였습니다. CUDA 시간에는 전송이 포함됩니다. [상세 검증](https://github.com/ACORN0415/vegan#original-vs-modified-validation)

### e1071 · Naive Bayes

- 행마다 호출하던 가우시안 밀도 계산을 클래스·변수 단위의 벡터 연산으로 묶었습니다. 확률 임계값, 결측 관측값 처리, 로그 점수의 정규화는 기존 계산을 따릅니다.
- 지원되는 수치형 모델은 배치 경로를 사용하며, 범주형 모델과 특수한 입력은 기존 경로에서 처리합니다.
- 결측 5%를 넣은 24,000행 예측은 6,877.3ms에서 100.9ms로 줄었습니다. 실제 `iris`와 Pima 데이터에서도 확률값이 일치했습니다. [상세 검증](https://github.com/ACORN0415/e1071#original-vs-modified-validation)

### irr · Krippendorff’s alpha

- 평가자 쌍마다 범주를 다시 검색하던 R 반복을, 범주 인덱스를 한 번 계산한 뒤 C에서 일치 행렬을 누적하는 방식으로 바꿨습니다.
- 대상과 평가자 쌍의 순회 순서, 결측값 처리, 가중치와 대칭 행렬 갱신은 기존과 같습니다.
- 평가자 24명 × 대상 3,000개, 결측 12%의 interval 사례에서 2,390.6ms가 8.29ms로 줄었습니다. [상세 검증](https://github.com/ACORN0415/irr#original-vs-modified-validation)

### Hmisc · rcorr

- Fortran의 변수 쌍 계산을 OpenMP로 나눴습니다. 각 스레드가 결측 제거와 Spearman 순위 계산에 필요한 작업 배열을 따로 사용합니다.
- 쌍별 합산과 순위 계산을 유지했습니다. 상관계수, 유효 표본 수, p값이 일치했습니다.
- 1,200 × 128 Spearman 입력에서 965.1ms가 163.5ms로 줄었습니다. R 4.1.2 호스트에서는 기존 R 래퍼와 Fortran 커널을 분리해 검증했습니다. [상세 검증](https://github.com/ACORN0415/Hmisc#original-vs-modified-validation)

### energy · 거리 공분산 순열 검정

- R 메인 스레드에서 기존 순서로 순열을 생성하고, 순열마다 독립적인 행렬 합산을 OpenMP 작업으로 분배했습니다. 각 합산의 순서도 유지해 순열 결과, p값, 최종 R 난수 상태가 일치했습니다.
- 1,200행·127회 순열에서 전체 CPU 호출이 384.6ms에서 164.7ms로 줄었습니다. CUDA는 이미 중심화된 행렬을 받는 별도 실험으로 제공됩니다. [상세 검증](https://github.com/ACORN0415/energy#original-vs-modified-validation)

### randomForest · 회귀 예측

- 수치형 회귀 예측에서는 관측 행을 스레드별로 분할하고, 각 행의 트리를 원래 순서대로 순회합니다. 재사용한 트리 예측 루틴이 담당 행의 결과를 씁니다.
- 분류, 범주형 예측 및 근접도 계산은 기존 경로를 사용합니다. 트리별 예측과 터미널 노드도 원본과 대조했습니다.
- 150트리에서 35,000행 예측은 347.1ms에서 61.2ms로 줄었습니다. [상세 검증](https://github.com/ACORN0415/randomForest#original-vs-modified-validation)

### cluster · 실루엣 실험

- 삼각 거리 배열을 순회하며 양쪽 관측치에 누적하던 계산을, 스레드가 각 관측치의 출력 행을 독점하는 방식으로 바꿨습니다. 관측치별 거리의 더하기 순서는 유지했습니다.
- 4,200행에서 원본 121.4ms, 수정본 8스레드 148.0ms였습니다. 거리 행렬을 이미 계산한 상태에서 측정했으며 이 구현은 실험용입니다. [상세 검증](https://github.com/ACORN0415/cluster#original-vs-modified-validation)

### FNN · kd-tree 질의

- ANN의 표준 kd-tree 검색에서 쓰던 공유 상태를 질의별 상태로 옮겼습니다. 트리는 공유하고, 각 스레드가 자신의 최근접 후보 큐를 재사용해 여러 질의를 처리합니다.
- 동점과 중복 관측값을 포함해 이웃 순서와 거리가 일치했습니다. 참조 12,000개·질의 4,000개·16차원에서 트리 구축을 포함해 2,204.1ms가 350.2ms로 줄었습니다. [상세 검증](https://github.com/ACORN0415/FNN#original-vs-modified-validation)

### dtw · 여러 시계열 쌍

- `dtwDist()`의 기본 수치형 행렬 계산에서 대상 시계열을 묶어 독립 R 프로세스에 나눕니다. 각 쌍에 대한 기존 동적 계획법을 그대로 사용하고 결과 순서와 차원 이름을 유지합니다.
- Unix 계열에서 R 옵션으로 병렬 실행을 선택합니다. 사용자 정의 인자가 있거나 작업 중 경고·오류가 발생하면 기존 경로에서 처리합니다.
- 길이 155의 시계열 1,344쌍에서 1,637.9ms가 704.8ms로 줄었습니다. 작은 Nottingham 기온 사례에서는 프로세스 실행 비용으로 원본이 더 빨랐습니다. [상세 검증](https://github.com/ACORN0415/dtw#original-vs-modified-validation)

### psych · 상관계수 신뢰구간

- 프로파일에서 큰 비용을 차지하던 신뢰구간 데이터 프레임의 반복 행 이름 지정을, 이름을 벡터로 만든 뒤 한 번에 적용하는 방식으로 바꿨습니다. 통계량 계산은 그대로 유지하고, 중복 이름은 기존 방식으로 처리합니다.
- 300 × 135 입력에서 신뢰구간을 켜면 1,213.4ms가 51.5ms로 줄었습니다. 신뢰구간을 끈 조건에서는 44.0ms와 47.3ms였습니다. [상세 검증](https://github.com/ACORN0415/psych#original-vs-modified-validation)

## 검증 자료

- 실제 데이터와 합성 데이터 **33개 사례**에서 원본과 수정본의 반환값, 속성, 경고가 모두 일치했습니다.
- Ryzen 5 5600, R 4.1.2, GPU는 RTX 3080에서 준비 호출 한 번 후 3회 중앙값을 기록했습니다. 합성 데이터 시드는 `20261203`입니다.
- [전체 성능 요약 CSV](benchmarks/validation-summary.csv)와 [검증 커밋 목록](benchmarks/fork-commits.csv)을 제공합니다.

```bash
git clone --recurse-submodules https://github.com/ACORN0415/r-package-performance.git
```

## 확장 검증

서브모듈은 아래 확장 변경을 검증한 커밋에 고정되어 있습니다. 위의 표와 기존 CSV는 1차 실험 결과입니다.

| 패키지 | 확장한 계산 |
|---|---|
| vegan | 22개 거리 지표의 공통 쌍 순회·결과 처리, 관측치 재배치, OpenMP |
| e1071 | 혼합형·범주형 Naive Bayes와 클래스 예측 배치화 |
| irr | 일치 행렬 범주 집계, 순서형 불일치 계산의 이차 시간 알고리즘 |
| Hmisc | 완전한 열의 순위와 중심화 결과 재사용 |
| energy | 연속 메모리에서 거리 중심화, 거리 계산 병렬화 |
| randomForest | 분류 트리 순회와 투표를 행 단위로 병렬화 |
| cluster | 거리 객체 복사 제거, 출력 행 타일 단위 누적 |
| FNN | 자기 질의·엔트로피·KL 계산에 kd-tree 작업 공간 재사용 |
| dtw | 무제한 윈도우의 임시 배열 제거, 기본 symmetric2 점화식 전용 경로 |
| psych | Spearman 순위 재사용, corr.p 신뢰구간 행 이름 일괄 처리 |

[확장 커밋 목록](benchmarks/expanded-fork-commits.csv) · [공통 비교](benchmarks/expanded-validation.csv) · [확장 경로별 비교](benchmarks/expanded-targeted.csv) · [vegan](benchmarks/expanded-vegan.csv) · [e1071](benchmarks/expanded-e1071.csv) · [irr](benchmarks/expanded-irr.csv)

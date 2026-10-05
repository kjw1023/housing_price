# 주택 가격 예측 - 구조·편의시설 기반 가격 영향 분석

**작성자:** 김정우 &nbsp;&nbsp;|&nbsp;&nbsp; **작성일:** 2026-10-06

---

## 📋 요약 (Executive Summary)

- **데이터:** `housing_price.csv`
- **규모:** 545개 관측치 × 13개 변수
- **문제 유형:** 회귀분석 (연속형 종속변수 예측)
- **종속변수:** `price` (주택 가격)
- **설명변수:** 수치형 5개 + 범주형 7개
- **최종 모델:** 도메인 반영 회귀모형 (`amenity` 점수 + 로그 변환 + 이상치 대체)

> 주택의 면적, 구조, 편의시설, 가구 상태가 주택 가격에 어떤 영향을 미치는지 분석했습니다. EDA와 회귀분석을 통해 `area`, `amenity`, `stories`, `bathrooms` 등이 가격 결정에서 가장 큰 영향력을 보였음을 확인했습니다. 최종 모형은 로그 가격 기준으로 **R² = 0.6947**, 원가격 기준으로 **R² = 0.6799**를 기록했으며, 주요 회귀 가정은 대체로 충족되었고 등분산성 위배만 HC3 강건 표준오차로 보완했습니다.

---

## 📁 폴더 구조

```text
housing_price/
├── 0. 데이터 분석 프로젝트 계획 보고서.md
├── 1. 프로잭트 개요.ipynb               # 데이터 구조 점검, 품질 검증, 기술통계량
├── 2. 탐색적 데이터 분석(EDA).ipynb    # 단변량, 이변량, 다변량 분석 및 변수 선택
├── 3. 모델링 및 결론.ipynb             # 회귀모델 비교, 진단, 해석
├── housing_price.csv                   # 원본 데이터셋
├── housing_qtcheck.xlsx                # 품질 점검 완료 데이터
├── housing_qtcheck_numerical_summary.xlsx
├── housing_qtcheck_categorical_summary.xlsx
├── README.md
└── LICENSE
```

---

## 🔍 분석 단계

### 1️⃣ 프로젝트 개요 ([1. 프로잭트 개요.ipynb](1.%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EA%B0%9C%EC%9A%94.ipynb))

#### 데이터 개요
- **크기:** 545행 × 13열
- **결측치:** 0건
- **중복값:** 0건
- **종속변수:** `price`
- **설명변수:**
  - 연속형: `area`, `bedrooms`, `bathrooms`, `stories`, `parking`
  - 범주형: `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`, `furnishingstatus`

#### 데이터 구조 분석

| 변수 | 범주/범위 | 해석 |
|---|---|---|
| `price` | 연속형 | 주택 매매 가격 |
| `area` | 연속형 | 주택 면적 |
| `bedrooms` | 정수형 | 침실 수 |
| `bathrooms` | 정수형 | 욕실 수 |
| `stories` | 정수형 | 층수 |
| `mainroad` | yes/no | 주요 도로 인접 여부 |
| `guestroom` | yes/no | 게스트룸 유무 |
| `basement` | yes/no | 지하실 유무 |
| `hotwaterheating` | yes/no | 온수 난방 유무 |
| `airconditioning` | yes/no | 에어컨 유무 |
| `parking` | 정수형 | 주차 가능 수 |
| `prefarea` | yes/no | 선호 지역 여부 |
| `furnishingstatus` | furnished / semi-furnished / unfurnished | 가구 상태 |

#### 기술통계량 주요 결과

- `price`는 중앙값보다 평균이 높은 우측 꼬리 분포를 보였고, 왜도 값은 약 **+1.212**로 확인됨
- `area`는 가격과 가장 강한 연관성을 보였고, 로그 변환 대상에 포함됨
- `hotwaterheating`은 yes 비중이 4.6%로 매우 낮아 해석 시 표본수 불균형을 고려해야 함
- `furnishingstatus`는 세 범주로 나뉘며 `unfurnished` → `semi-furnished` → `furnished` 순서의 가격 상승 경향이 나타남

---

### 2️⃣ 탐색적 데이터 분석 (EDA) ([2. 탐색적 데이터 분석(EDA).ipynb](2.%20%ED%83%90%EC%83%89%EC%A0%81%20%EB%8D%B0%EC%96%B4%20%EB%B6%84%EC%84%9D(EDA).ipynb))

#### 단변량 분석

**종속변수 `price`:**
- 분포는 우측으로 치우쳐 있으며, 로그 변환이 필요하다는 점이 확인됨
- 왜도: **+1.212**
- 히스토그램 형태는 단봉이지만 상단 꼬리가 길게 나타남
- 이상치로 보이는 값도 실제 고가 주택 구간의 특성으로 파악되어 단순 제거보다 보수적인 대체 방식이 채택됨

**독립변수:**
- `area`: 우측 편향, 2.2% 이상치 존재 → 로그 변환 필요
- `bedrooms`, `bathrooms`, `stories`, `parking`: 정수형 변수로서 별도 변환 불필요

#### 이변량 분석

**상관분석: 연속형 변수 → `price`**

| 변수 | Spearman ρ | 강도 | 해석 | 채택 |
|---|---|---|---|---|
| `area` | +0.603 | Moderate | 가장 강한 설명력 | ✅ |
| `bathrooms` | +0.480 | Moderate | 유의한 양의 관계 | ✅ |
| `bedrooms` | +0.391 | Moderate | 의미 있는 관계 | ✅ |
| `parking` | +0.365 | Moderate | 양의 관계 | ✅ |
| `stories` | +0.363 | Moderate | 양의 관계 | ✅ |

**T-검정 (2집단 명목형 변수 → `price`)**

| 변수 | p값 | 방향 | 해석 | 채택 |
|---|---|---|---|---|
| `mainroad` | <0.001 | no < yes | 도로 접근이 좋은 집이 더 비싸다 | ✅ |
| `guestroom` | <0.001 | no < yes | 게스트룸 보유가 가격 상승과 연결 | ✅ |
| `basement` | <0.001 | no < yes | 지하실 보유가 유리 | ✅ |
| `hotwaterheating` | 0.046 | no < yes | 유의하지만 표본 수 불균형 감안 | 🟡 |
| `airconditioning` | <0.001 | no < yes | 에어컨 영향 매우 큼 | ✅ |
| `prefarea` | <0.001 | no < yes | 선호 지역 가격 상승 | ✅ |

**ANOVA (3집단 명목형 변수 → `price`)**

| 변수 | 결과 | 해석 | 채택 |
|---|---|---|---|
| `furnishingstatus` | p < 0.001 | `unfurnished < semi-furnished < furnished` 순서 | ✅ |

#### 다변량 분석
- 연속형 변수 간 상관분석 결과, 최대 상관계수는 0.7 미만으로 다중공선성 우려가 낮음
- 따라서 수치형 변수들을 그대로 투입해도 모델 안정성이 유지됨

#### 최종 변수 선택

| 채택여부 | 변수 | 근거 |
|---|---|---|
| ✅ | `area` | 가격과 가장 강한 단조 관계 |
| ✅ | `furnishingstatus` | 3개 범주 간 차이 명확 |
| ✅ | `bathrooms` | 유의한 양의 관계 |
| ✅ | `bedrooms` | 가격과 유의한 관계 |
| ✅ | `parking` | 유의한 관계 |
| ✅ | `stories` | 유의한 관계 |
| ✅ | `airconditioning` | 매우 강한 차이 |
| ✅ | `prefarea` | 유의한 차이 |
| ✅ | `mainroad` | 유의한 차이 |
| ✅ | `guestroom` | 유의한 차이 |
| ✅ | `basement` | 유의한 차이 |
| 🟡 | `hotwaterheating` | 유의하지만 표본 수가 매우 적어 해석에 주의 필요 |

---

### 3️⃣ 모델링 및 결론 ([3. 모델링 및 결론.ipynb](3.%20%EB%AA%A8%EB%8D%B8%EB%A7%81%20%EB%B0%8F%20%EA%B2%B0%EB%A1%A0.ipynb))

#### 회귀모델 비교

분석에서는 기준선 모델부터 로그 변환, 이상치 대체, VIF 기반 제거, 스케일링을 순서대로 적용하며 모델 성능을 비교했습니다. 이후 실무적 의미를 반영하기 위해 `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`를 더해 `amenity` 점수로 합산한 도메인 모형을 추가했습니다.

#### 최종 모델

최종적으로 채택된 모형은 다음과 같습니다.

- `log(price) ~ log(area) + log(bathrooms) + log(stories) + parking + amenity + furnishingstatus_2`

이 모델은 주택 가격의 변동을 구조적 특성, 편의시설 수준, 가구 상태 세 축으로 설명하는 형태로 구성되었습니다.

#### 최종 모형 성능

| 지표 | 값 |
|---|---:|
| 로그가격 척도 R² | 0.6947 |
| 수정 R² | 0.6913 |
| 원가격 척도 R² | 0.6799 |
| RMSE | 약 1,057,250 |
| MAE | 약 758,575 |
| F 통계량 | F(6, 538) = 204.03 |
| p값 | p < 0.001 |

즉, 최종 모델은 주택 가격의 약 **69%**를 설명하는 수준의 성능을 보였고, 구조와 편의시설 정보만으로도 가격 차이를 상당 부분 설명할 수 있음을 보여주었습니다.

---

## 📊 주요 변수 해석

### 1. 면적과 편의시설의 영향력
- **`amenity`**: 표준화 영향력 기준 가장 큰 변수로 나타남 (`β = 0.341`)
- **`area`**: 편의시설과 비슷한 수준으로 큰 영향력 (`β = 0.337`)
- 다른 조건이 동일할 때, 편의시설 수와 면적이 커질수록 가격이 상승하는 것으로 해석됨

### 2. 구조적 요소의 영향력
- **`stories`**: 층수가 높을수록 가격이 상승하는 경향 (`β = 0.237`)
- **`bathrooms`**: 욕실 수가 많을수록 가격이 상승하는 경향 (`β = 0.234`)
- **`parking`**: 주차 공간 수가 증가할수록 가격이 소폭 상승 (`β = 0.116`)

### 3. 가구 상태의 영향력
- **`furnishingstatus`**는 `unfurnished` → `semi-furnished` → `furnished` 순으로 가격이 상승하는 경향을 보임
- 특히 가구 상태는 단순한 인테리어 수준을 넘어 주거 품질 인식과 연결되어 있음을 시사함

---

## 🧪 회귀가정 진단

| 가정 | 결과 | 해석 |
|---|---|---|
| 선형성 | Ramsey RESET p = 0.6752 | 선형성 가정 충족 |
| 정규성 | K-S p = 0.3305 | 잔차의 정규성 확보 |
| 등분산성 | Breusch-Pagan p = 0.0196 | 등분산성 위배 신호, HC3 보정 필요 |
| 독립성 | Durbin-Watson = 1.3104 | 자기상관 가능성 일부 존재 |
| 다중공선성 | 최대 VIF = 1.45 | 공선성 문제 미미 |

### 진단 해석
- 회귀모형의 전반적인 적합성은 양호하였고, 다중공선성도 심각하지 않았음
- 다만 등분산성 가정은 약간 위배되었기 때문에 `HC3` 강건 표준오차를 기준으로 유의성을 해석하는 것이 적절함
- 실무적 의미는 분명하지만, 자료는 횡단면 관찰치이므로 인과관계라기보다 연관관계 설명에 가깝다는 점을 유의해야 함

---

## 🎯 핵심 결과 요약

| 항목 | 내용 |
|---|---|
| 최종 모형 | `log(price) ~ log(area) + log(bathrooms) + log(stories) + parking + amenity + furnishingstatus_2` |
| 예측 성능 | R² = 0.6947(로그척도), R² = 0.6799(원가격척도) |
| 가장 영향력 큰 변수 | `amenity`, `area` |
| 구조적 요인 | `stories`, `bathrooms`, `parking` |
| 설명변수 해석 | 편의시설 수준과 면적이 가격을 가장 크게 좌우 |
| 결론 | 주택 가격은 단순히 방 개수보다 실제 규모와 편의성의 조합으로 설명되는 경향 |

---

## 🧠 주요 발견

### 1. 면적이 가장 큰 가격 결정 요인
- `area`는 주택 가격과 가장 강한 상관관계를 보였고, 회귀모형에서도 가장 큰 설명력을 유지함
- 면적은 가격을 좌우하는 핵심 요소로 판단됨

### 2. 편의시설 점수의 중요성
- `amenity`는 주택의 접근성, 에어컨, 지하실, 게스트룸, 지역 선호 여부 등을 종합해 반영하는 변수로서, 구조적 특성과 함께 가격 상승을 설명하는 핵심 요인으로 작동함
- 여러 편의시설을 보유한 집일수록 가격이 높게 나타남

### 3. 구조적 요소는 부가적 가치 창출
- 층수와 욕실 수는 면적·편의시설에 이어 유의한 양의 영향을 보였음
- 이는 주택의 내부 활용도와 생활 편의성이 가격에 반영된다는 해석이 가능함

### 4. 가구 상태도 가격 차이를 만든다
- `furnishingstatus`는 가격과 명확한 구분을 보였고, `unfurnished`와 `furnished` 사이에 차이가 존재함
- 실거주 목적의 주택은 내부 상태가 시장 가치에 반영되는 것으로 보임

---

## ⚠️ 한계점 및 추후 개선 방향

### 한계점
- 본 분석은 **관찰자료 기반 회귀분석**이므로 인과관계를 단정할 수 없음
- 주요 데이터가 주택의 물리적 특성과 편의시설에 집중되어 있어, 위치, 교통, 학교, 주변 환경 등 외부 변수는 반영되지 않았음
- `hotwaterheating`처럼 표본이 적은 범주는 해석 시 주의가 필요함
- 등분산성 위배와 독립성 가정의 일부 약화가 있어, 회귀 결과를 과신할 수 없음

### 후속 분석 제안
- 지역별, 학교/교통 접근성, 주변 시세를 추가해 입지 변수 반영
- 교차검증이나 학습-검증 분할을 활용해 일반화 성능 검증
- `amenity` 점수를 단순 합산 방식이 아니라 시설별 가중치 또는 상호작용항으로 확장
- `area × amenity`, `stories × parking` 같은 상호작용 효과 탐색

---

## 🔧 기술 스택

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-0.14%2B-2C5F6E?logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7%2B-11557C?logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-4C72B0?logoColor=white)

---

## 🚀 최종 결론

본 프로젝트는 주택 가격을 예측하는 회귀 분석을 수행하고, 변수의 설명력과 회귀 가정을 체계적으로 검증한 사례입니다. 핵심 결론은 다음과 같습니다.

1. **주택 가격은 면적과 편의시설 수준에 가장 크게 영향을 받는다.**
2. **`area`와 `amenity`는 가장 강한 예측 요인으로 나타났다.**
3. **층수, 욕실 수, 주차 공간, 가구 상태도 가격 결정에 유의한 영향을 미친다.**
4. **회귀모형은 양호한 설명력을 보였지만, 지역/입지 변수 부족과 등분산성 문제를 보완할 여지가 있다.**

결론적으로, 주택 시장 분석에서 단순한 방 개수보다 **규모와 생활 편의성**을 함께 고려한 접근이 더 적합하며, 향후 입지요인을 추가하면 더 현실적인 가격 예측 모델로 발전시킬 수 있습니다.
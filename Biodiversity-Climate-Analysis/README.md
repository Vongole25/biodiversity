# Biodiversity × Climate × Pollution Analysis

**Korea Ministry of Environment Public Competition · Finalist (Top ~9)** · 2025
**Team Project** · Korea University, Sejong

> 기후변화와 대기오염이 한반도 종다양성·철새 도래지에 미치는 영향을
> 통계 모델링 + 머신러닝 + 베이지안 분석으로 종합 규명한 학부 팀 프로젝트.

---

## 🎯 Research Question

기후 변수와 대기오염이 한반도 지역별 종다양성(특히 철새 도래지) 회복력에
어떤 영향을 미치는가? 그리고 어느 지역이 환경 스트레스에 취약한가?

## 📦 Data

| Source | Variables | Notes |
|---|---|---|
| 조류 센서스 | Shannon · Simpson · Richness · DI · RI · Evenness | 지역×연월 |
| Copernicus ERA5 (cdsapi) | 기온, 상대/절대습도, 풍속벡터(u/v), 와도, 운량 | API 수집 |
| 환경부 대기오염 | NO₂, O₃, SO₂, PM10, CO | 측정소 좌표 매칭 |
| 산맥 구분 | 4구역 (소백 좌, 소백-태백 사이, 태백 우, 제주) | |

3,616 행 (결측치 제거 후) · 지역×시점 패널 데이터.

## 🛠 Methodology

### 1. Data Collection & Integration
- `01_data_collection_climate_era5.ipynb` — Copernicus CDS API로 ERA5 기후 변수 일괄 수집
- `02_data_preprocessing.ipynb` — 종 다양성 지수 계산, 미세먼지 측정소 좌표 매칭, 시계열 wide-form 변환
- `03_eda_climate_pollution_map.ipynb` — 기후·오염 변수 결합 후 결측 처리, 시각화
- `04_eda_biodiversity_trends.ipynb` — 종다양성 연도별 추세 분석

### 2. Clustering
- `05_spatial_clustering.ipynb` — Hierarchical / KMeans / DBSCAN × Euclidean / Manhattan / Cosine, 군집간 거리 매트릭 비교
- `06_timeseries_clustering.ipynb` — **PCA + KMeans + DTW**, grid search로 최적 (k, dim, metric) 탐색, 실루엣 계수 평가

### 3. Predictive Modeling & Interpretability
- `07_xgboost_shap_feature_importance.ipynb` — **XGBoost + SHAP** 로 종다양성 예측 + 변수 중요도 해석
- `08_random_forest_baseline.ipynb` — Random Forest baseline (Geopandas 공간 결합 포함)

### 4. 🔥 Event Detection · Resilience · Bayesian What-if
- `09_event_detection_resilience_bayesian.ipynb`
  - **이벤트 탐지**: 6개 환경변수(NO₂, CO, SO₂, O₃, PM10, temp)의 z-score 기반 이상치 탐지
  - **회복 스텝 계산**: 이벤트 발생 후 종다양성 metric이 최저점에 도달하는 delay → 회복까지 step
  - **취약지역 식별**: direct 이벤트(즉시 영향)만 필터링한 지역별 vulnerability 산정
  - **베이지안 회귀 + what-if 분석**: 취약지역에 대해 환경변수 시나리오별 종다양성 변화 시뮬레이션

## 🏆 Result

환경부 환경공모전 **본선 진출 / 최종 ~9위**.

## 🛠 Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `XGBoost` · `SHAP` · `PyMC / scipy.stats`
`cdsapi (ERA5)` · `GeoPandas` · `tslearn (DTW)` · `matplotlib` · `seaborn`

## 📂 Repository Structure

```
Biodiversity-Climate-Analysis/
├── README.md
├── .gitignore
├── notebooks/
│   ├── 01_data_collection_climate_era5.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_eda_climate_pollution_map.ipynb
│   ├── 04_eda_biodiversity_trends.ipynb
│   ├── 05_spatial_clustering.ipynb
│   ├── 06_timeseries_clustering.ipynb
│   ├── 07_xgboost_shap_feature_importance.ipynb
│   ├── 08_random_forest_baseline.ipynb
│   └── 09_event_detection_resilience_bayesian.ipynb  ⭐ 핵심
└── report/
    └── 기후변화_종다양성_철새도래지_분석_보고서.hwp
```

## ⚙️ Reproducibility Notes

**Copernicus CDS API**: `01_data_collection_climate_era5.ipynb` 실행에는 본인의 CDS API key가 필요합니다.

1. https://cds.climate.copernicus.eu/profile 에서 키 발급
2. 노트북의 `YOUR_CDS_API_KEY_HERE` 자리에 입력 (또는 `~/.cdsapirc` 사용 권장)

**원본 데이터**: 조류 센서스·환경부 대기오염 원자료는 라이선스 문제로 본 repo에 포함하지 않습니다.

---

## 👥 Team

학부 팀 프로젝트 (Korea University, Sejong). 보고서 작성: 강승배.
개인 기여도 상세는 추후 업데이트 예정.

## 👤 Author

**Sunjae Lee** (이선재) · Korea University, Sejong — Big Data Major
📝 [Blog](https://it-study-2002.tistory.com/) · ✉ leeseonjae0111@gmail.com
🔗 GitHub: [@Vongole25](https://github.com/Vongole25)

> Preparing for **NLP graduate school admission (2027 Spring intake)**.

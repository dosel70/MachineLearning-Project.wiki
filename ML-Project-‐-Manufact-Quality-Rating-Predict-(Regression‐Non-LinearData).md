# 📈 비선형 회귀 분석 프로젝트

## 제품의 품질평가 점수를 예측하는 회귀분석 프로젝
<img src='https://www.s-ge.com/sites/default/files/styles/sge_header_lg/public/static/images/advanced-manufacturing-industrial-robot-with-conveyor-in-manufacture-factory-concept.jpg?itok=rVis9kL_' width="800px">   

### 📌 데이터 세트 주제  
- 해당 데이터 세트는 다양한 프로세스 매개변수와 제품 품질 간의 관계를 탐색하도록 설계되었습니다.  
- 이러한 제품 제조에 필요한 특성을 나타내는 Feature들을 활용하여 제품의 품질 평가 점수를 예측합니다.

### 📌 컬럼별 설명  
- Temperature (°C) : 제조 과정 중 온도를 섭씨 단위로 나타냅니다. 온도는 많은 제조 공정에서 중요한 역할을 하며 재료 특성과 제품 품질에 영향을 미칩니다. 

- Pressure (kPa) :  제조 과정에서 가해지는 압력으로 킬로파스칼(kPa) 단위로 측정됩니다. 압력은 재료 변형과 제조 공정의 전반적인 결과에 영향을 미칠 수 있습니다.  
 
- Temperature x Pressure : 이 기능은 온도와 압력을 곱한 값으로, 두 공정 매개변수의 결합 효과를 포착합니다.  

- Material Fusion Metric (재료 융합 지표) : 온도의 제곱과 압력의 세제곱의 합으로 계산되는 파생 지표입니다. 이는 제조 공정 중 재료 융합 관련 측정을 나타냅니다.  

- Material Transformation Metric (재료 변환 지표) : 온도의 세제곱에서 압력의 제곱을 뺀 값으로 계산되는 또 다른 파생 지표입니다. 이는 재료 변형 역학에 대한 통찰력을 제공합니다.  

- Quality Rating : 목표변수인 '품질평가'는 생산된 품목의 전반적인 품질평가를 나타낸다. 품질은 제조에 있어서 중요한 측면이며, 이 등급은 최종 제품의 품질을 측정하는 척도로 사용됩니다.



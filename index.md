---
lang: ko
ref: home
permalink: /
title: PHM in Practice
subtitle: 실제 센서 데이터를 활용한 PHM 구현사례와 실습 코드
description: "건전성예측관리(PHM) 실습 플랫폼. 실제 센서 데이터, Python 및 Google Colab 코드로 이상감지, 고장진단, 잔여수명 예측을 학습합니다."
seo_title: "PHM in Practice | 건전성예측관리 데이터세트 및 Python 실습"
---
<!-- 맨 위 설정 부분은 title, subtitle 글자만 고치세요. 이 아래 본문은 자유롭게 고치면 됩니다. 문단 사이는 빈 줄 하나로 띄웁니다. -->

건전성예측관리(Prognostics and Health Management, PHM)는 센서신호로 시스템의 현재 상태를 진단하고 향후 고장을 예측하는 기술체계이다. PHM은 항공우주, 플랜트, 제조설비, 로봇 등 높은 안전과 신뢰성이 요구되는 산업에서 미래형 정비전략인 예지정비(Predictive Maintenance)를 구현하는 핵심기술로 주목받고 있다.

저자들은 PHM의 중요성을 알리고 널리 보급하기 위해 [*PHM in Practice: A Hands-on Guide to Architecting PHM Systems with Real-world Datasets*](/book-contents/)를 집필하였다. 교재는 이상감지, 고장진단, 잔여수명 예측에 이르는 PHM의 전 과정을 체계적으로 다룬다. 다양한 산업의 장비와 시스템에서 수집한 실제 데이터와 Google Colab에서 실행할 수 있는 코드를 제공하고, 구현 절차와 결과 해석 방법을 교재에서 설명하여, 독자가 직접 PHM을 구현하고 실습할 수 있도록 하였다. [사용된 데이터세트](/book-datasets/)는 베어링·기어·모터·배터리와 같은 단위 구성품에서 유압시스템·로봇·터보제트엔진에 이르기 까지 다양하며, AI기법은 ANN·CNN·LSTM·Transformer를 비롯 시계열 파운데이션 모델을 포함하였다. 

본 웹사이트 **PHM in Practice**는 교재의 개념과 방법론을 새로운 적용 대상으로 확장하는 온라인 실습 플랫폼이다. 교재에서 다루지 않은 PHM 구현사례를 소개하며, 문제정의부터 데이터 전처리, 모델 구성과 결과 해석에 이르는 절차를 실습 코드와 함께 제공한다. 새로운 데이터가 확보될 때마다 구현사례를 계속 추가할 예정이다.

각 구현사례는 교재의 개념과 방법론을 바탕으로 하므로, 교재를 통해 PHM의 전체 흐름을 이해하고 관련 내용을 선행 학습한 후 실습하는 것을 권장한다. 코드 실행만으로는 적용 방법의 선택 이유와 조건, 결과의 의미와 한계를 충분히 이해하기 어렵기 때문이다.

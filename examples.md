---
lang: ko
ref: examples
permalink: /examples/
title: PHM Examples
subtitle: PHM 구현사례
---
<!-- 새 사례 추가: 사례 HTML 파일을 cases 폴더에 올린 뒤, 맨 아래에 "## [사례 제목](/cases/파일이름.html)" 한 줄과 설명 문단을 추가하면 됩니다. -->

이곳에서는 교재에서 다루지 않은 PHM 구현사례를 소개한다.

세계 각국의 연구기관과 기업은 여러 산업 분야의 설비와 부품에서 수집한 데이터를 PHM 등 관련 연구에 활용할 수 있도록 공개하고 있다. 이러한 데이터세트는 여러 공개 데이터 저장소에서 찾아볼 수 있다. 데이터세트별 적용 산업, 대상 설비·부품, 제공처는 <a href="/assets/data/PHM_Industrial_Open_Datasets-ko.xlsx" data-dataset-catalog>공개 데이터세트 목록</a>에서 확인할 수 있다. 본 사이트에서는 이 가운데 이상감지, 고장진단, 잔여수명 예측 등 PHM 적용 목적에 맞는 데이터세트를 선별해 구현사례를 소개한다.

관련 실습 노트북과 데이터세트는 교재에서 안내한 주소와 동일한 [tinyurl.com/phm-practice](https://tinyurl.com/phm-practice)에서 제공한다.

<div>
<link rel="stylesheet" href="/assets/css/dataset-catalog.css">
<dialog id="dataset-catalog" aria-labelledby="dataset-catalog-title" data-sheet="데이터 목록" data-loading="목록을 불러오는 중입니다." data-error="목록을 불러올 수 없습니다. Excel 파일을 내려받아 확인하세요.">
  <header class="catalog-header">
    <h2 id="dataset-catalog-title">공개 데이터세트 목록</h2>
    <div class="catalog-actions">
      <a href="/assets/data/PHM_Industrial_Open_Datasets-ko.xlsx" download>Excel 다운로드</a>
      <form method="dialog"><button autofocus>닫기</button></form>
    </div>
  </header>
  <p class="catalog-status" role="status"></p>
  <div class="catalog-content" tabindex="0" role="region" aria-labelledby="dataset-catalog-title" hidden></div>
</dialog>
<script defer src="/assets/js/xlsx-0.20.3.min.js"></script>
<script defer src="/assets/js/dataset-catalog.js"></script>
</div>

## [터빈발전기 윤활시스템의 데이터기반 이상감지 및 건전성진단](/cases/TGLS_Data_Driven_Diagnosis_ko.html)

터빈발전기 윤활시스템의 압력·온도·유량 및 진동 데이터를 활용하여 이상감지와 구성품의 결함 여부·심각도 진단을 수행한다. 센서 특징의 구성과 진단 방법에 따른 결과를 비교하고, 구성품 결함이 베어링의 운전 상태에 미치는 영향을 분석한다.

## [터빈발전기 윤활시스템의 전문가 진단 논리를 이용한 고장진단](/cases/TGLS_Expert_Logic_Diagnosis_ko.html)

정상 운전 데이터로 구축한 정상거동모델과 전문가 진단 논리를 이용하여, 고장 학습 데이터 없이 윤활유 냉각기의 냉각성능저하와 막힘을 진단하는 과정을 소개한다. 센서 잔차와 이상징후를 분석하고 진단 결과를 평가한다.

## [가스터빈 전문가 진단 논리를 이용한 이상감지 및 고장진단](/cases/B01_FaultTree_Diagnosis_ko.html)

가스터빈 설비의 전문가 진단 논리도를 구조화하고 정상거동모델의 이상감지 결과와 연계하여 고장모드를 판정한다. 터빈발전기 윤활시스템(TGLS)의 실측 센서 데이터로 냉각성능저하와 냉각기 막힘을 비교하고, 윤활유 냉각기 수측 오염의 진단 논리를 적용한 구현 결과를 설명한다.

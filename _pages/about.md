---
permalink: /
title: "안녕하세요, 허지혜입니다"
author_profile: true
redirect_from:
  - /about/
---

<p id="about" class="portfolio-intro">지역사회와 일상에서 만나는 질문을 데이터로 살펴봅니다. 공공데이터를 분석하고, 시각화와 머신러닝으로 결과를 탐색할 수 있는 프로젝트를 만듭니다.</p>

<h2 id="projects">Selected Projects</h2>
<div class="portfolio-grid">
<article class="portfolio-card">
  <a href="https://github.com/jihyeheo-byte/civic-empathy-milieu">
    <img class="portfolio-card__image" src="{{ '/images/project-civic.png' | relative_url }}" alt="" width="744" height="288">
    <div class="portfolio-card__body">
      <p class="portfolio-card__topic">지역사회 데이터 · 탐색적 분석</p>
      <h3>시민 공감형 Milieu <span aria-hidden="true">↗</span></h3>
      <p>부산 주택화재 통계와 공간환경 지표를 비교해 우선 검토할 지역을 살펴봤습니다.</p>
    </div>
  </a>
</article>
<article class="portfolio-card">
  <a href="https://github.com/jihyeheo-byte/winter-festival-dashboard">
    <img class="portfolio-card__image" src="{{ '/images/project-festival.png' | relative_url }}" alt="" width="744" height="288">
    <div class="portfolio-card__body">
      <p class="portfolio-card__topic">인터랙티브 시각화 · Python Dash</p>
      <h3>겨울 축제 탐색 대시보드 <span aria-hidden="true">↗</span></h3>
      <p>날짜와 지역으로 축제를 찾고, 테마별 운영 기간과 일정이 겹치는 시기를 비교합니다.</p>
    </div>
  </a>
</article>
<article class="portfolio-card">
  <a href="https://github.com/jihyeheo-byte/seoul-bike-demand-forecasting">
    <img class="portfolio-card__image" src="{{ '/images/project-bike.png' | relative_url }}" alt="" width="744" height="288">
    <div class="portfolio-card__body">
      <p class="portfolio-card__topic">머신러닝 · 팀 프로젝트</p>
      <h3>서울시 공공자전거 익일 수요예측 <span aria-hidden="true">↗</span></h3>
      <p>대여 기록과 날씨 등 공공데이터를 활용해 대여소별 다음 날 대여 건수를 예측합니다.</p>
    </div>
  </a>
</article>
<article class="portfolio-card">
  <a href="https://github.com/jihyeheo-byte/k-shipbuilding-hackathon">
    <img class="portfolio-card__image" src="{{ '/images/project-ship.png' | relative_url }}" alt="" width="744" height="288">
    <div class="portfolio-card__body">
      <p class="portfolio-card__topic">해커톤</p>
      <h3>K-조선 해커톤 <span aria-hidden="true">↗</span></h3>
      <p>K-조선 해커톤 프로젝트의 저장소입니다.</p>
    </div>
  </a>
</article>
</div>

<style>
  #about, #projects { scroll-margin-top: 5rem; }
  .page__content .portfolio-intro {
    max-width: 43rem;
    margin: 0.8rem 0 2.2rem;
    font-size: 1.06em;
    line-height: 1.8;
    word-break: keep-all;
    overflow-wrap: break-word;
  }
  .portfolio-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
    margin: 1.2rem 0 2.5rem;
  }
  .portfolio-card {
    display: flex;
    border: 1px solid var(--global-border-color, #d6ccc6);
    border-radius: 14px;
    overflow: hidden;
    background: var(--global-bg-color, #fff);
  }
  .page__content .portfolio-card a {
    width: 100%;
    color: inherit;
    text-decoration: none;
  }
  .portfolio-card a:focus-visible { outline: 3px solid currentColor; outline-offset: -4px; }
  .portfolio-card a:hover h3, .portfolio-card a:focus-visible h3 {
    text-decoration: underline;
    text-underline-offset: 0.18em;
  }
  .portfolio-card__image { display: block; width: 100%; height: auto; }
  .portfolio-card__body { padding: 0.95rem 1rem 1.1rem; }
  .page__content .portfolio-card__body p { margin: 0; font-size: 0.83em; line-height: 1.62; }
  .page__content .portfolio-card__body h3 {
    margin: 0.35em 0;
    padding: 0;
    font-size: 1em;
    line-height: 1.35;
    word-break: keep-all;
  }
  .portfolio-card h3 span { white-space: nowrap; }
  .portfolio-card__topic { font-weight: 600; }
  @media (max-width: 620px) {
    .portfolio-grid { grid-template-columns: minmax(0, 1fr); }
  }
</style>

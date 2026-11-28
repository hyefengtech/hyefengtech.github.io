---
layout: page
title: Connect
description: "인지니어스와 기술, 디지털 인문학, 콘텐츠, 오리지널 IP 및 창작 프로젝트에 관한 협업과 소통의 가능성을 열어보세요."
permalink: /connect/
---

<style>
.connect-page {
  max-width: 720px;
  padding: 12px 0 40px;
  color: #302e3c;
}

.connect-page__eyebrow {
  display: block;
  margin-bottom: 16px;
  color: #7965bd;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: .12em;
}

.connect-page__headline {
  margin: 0 0 22px;
  font-size: clamp(25px, 5vw, 36px);
  font-weight: 700;
  line-height: 1.45;
  letter-spacing: -.045em;
}

.connect-page__intro {
  color: #625d70;
  font-size: 16px;
  line-height: 1.9;
}

.connect-page__section {
  margin-top: 36px;
  padding-top: 26px;
  border-top: 1px solid #e8e3f0;
}

.connect-page__section h2 {
  margin: 0 0 18px;
  font-size: 21px;
  font-weight: 700;
}

.connect-page__grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.connect-page__card {
  padding: 20px;
  border: 1px solid #e8e3f0;
  border-left: 3px solid #a797d3;
  background: #faf9ff;
}

.connect-page__card h3 {
  margin: 0 0 10px;
  font-size: 16px;
  font-weight: 700;
}

.connect-page__card p {
  margin: 0;
  color: #716c7d;
  font-size: 14px;
  line-height: 1.75;
}

.connect-page__link {
  display: inline-block;
  margin: 8px 8px 8px 0;
  padding: 11px 18px;
  border: 1px solid #e8e3f0;
  background: #faf9ff;
  color: #6653a8;
  font-size: 14px;
  font-weight: 650;
  text-decoration: none;
}

.connect-page__link:hover {
  background: #f4f0fc;
}

@media (max-width: 520px) {
  .connect-page__grid {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="connect-page" markdown="0">

  <span class="connect-page__eyebrow">
    CONNECT WITH US
  </span>

  <h2 class="connect-page__headline">
    서로 다른 생각이 만나<br>
    새로운 가능성이 시작됩니다.
  </h2>

  <p class="connect-page__intro">
    인지니어스는 인문과 기술, 상상력이 만나는 지점에서
    새로운 경험과 이야기를 만들어갑니다.
  </p>

  <p class="connect-page__intro">
    기술과 창작에 대한 고민을 나누고,
    서로의 경험을 연결하며 새로운 협업의 가능성을
    탐구하고 싶습니다.
  </p>

  <section class="connect-page__section">

    <h2>Areas of Interest</h2>

    <div class="connect-page__grid">

      <div class="connect-page__card">
        <h3>Software &amp; Technology</h3>
        <p>소프트웨어 개발, 기술 실험 및 새로운 서비스에 관한 협업</p>
      </div>

      <div class="connect-page__card">
        <h3>Digital Humanities</h3>
        <p>디지털 인문학, 인문학 연구와 기술의 융합</p>
      </div>

      <div class="connect-page__card">
        <h3>Content &amp; Original IP</h3>
        <p>콘텐츠, 스토리텔링, 세계관과 오리지널 IP 개발</p>
      </div>

      <div class="connect-page__card">
        <h3>Creative Ventures</h3>
        <p>새로운 아이디어, 창작 프로젝트와 비즈니스의 가능성</p>
      </div>

    </div>

  </section>

  <section class="connect-page__section">

    <h2>Get in Touch</h2>

    <p class="connect-page__intro">
      인지니어스의 활동과 프로젝트를 둘러보세요.
    </p>

    {% if site.contact_email %}
      <a class="connect-page__link"
         href="mailto:{{ site.contact_email | escape }}">
        Email ↗
      </a>
    {% endif %}

    <a class="connect-page__link"
       href="https://worldplay.kr"
       target="_blank"
       rel="noopener noreferrer">
      Worldplay ↗
    </a>

    <a class="connect-page__link"
       href="{{ '/projects/' | relative_url }}">
      Projects ↗
    </a>

  </section>

</div>

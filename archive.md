---
layout: page
title: Archive
description: "인지니어스 기술블로그의 전체 기록입니다. 소프트웨어 개발, 디지털 인문학, 기술 연구, 콘텐츠와 프로젝트에 관한 글을 연도별로 살펴볼 수 있습니다."
permalink: /archive/
---

<style>
.archive-page {
  max-width: 720px;
  padding: 8px 0 30px;
  color: #302e3c;
}

.archive-page__intro {
  margin: 0 0 12px;
  color: #625d70;
  font-size: 15px;
  line-height: 1.85;
}

.archive-page__count {
  margin: 0 0 36px;
  color: #858092;
  font-size: 14px;
}

.archive-page__year {
  margin: 36px 0 14px;
  color: #7965bd;
  font-size: 25px;
  font-weight: 700;
  letter-spacing: -.035em;
}

.archive-page__list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.archive-page__item {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 18px;
  margin: 0;
  padding: 15px 0;
  border-top: 1px solid #e8e3f0;
  list-style: none;
}

.archive-page__link {
  min-width: 0;
  color: #302e3c;
  font-size: 16px;
  font-weight: 550;
  line-height: 1.65;
  text-decoration: none;
  overflow-wrap: anywhere;
  transition: color .18s ease;
}

.archive-page__link:hover,
.archive-page__link:focus-visible {
  color: #7965bd;
  text-decoration: underline;
  text-underline-offset: 4px;
}

.archive-page__date {
  flex-shrink: 0;
  color: #858092;
  font-size: 12px;
  white-space: nowrap;
}

.archive-page__empty {
  color: #858092;
  font-size: 15px;
}

.archive-page__navigation {
  margin-top: 36px;
}

.archive-page__navigation a {
  display: inline-block;
  padding: 10px 16px;
  border: 1px solid #e8e3f0;
  background: #faf9ff;
  color: #6653a8;
  font-size: 14px;
  font-weight: 650;
  text-decoration: none;
}

.archive-page__navigation a:hover,
.archive-page__navigation a:focus-visible {
  background: #f4f0fc;
}

@media (max-width: 520px) {
  .archive-page__item {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
    padding: 13px 0;
  }

  .archive-page__link {
    font-size: 15px;
  }

  .archive-page__year {
    font-size: 23px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .archive-page__link {
    transition: none;
  }
}
</style>

<div class="archive-page" markdown="0">

  <p class="archive-page__intro">
    {{ page.description | escape }}
  </p>

  <p class="archive-page__count">
    전체 {{ site.posts.size }}개의 기록
  </p>

  {% if site.posts.size > 0 %}

    {% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

    {% for year in posts_by_year %}

      <section class="archive-page__section"
               aria-labelledby="archive-year-{{ year.name }}">

        <h2 class="archive-page__year"
            id="archive-year-{{ year.name }}">
          {{ year.name }}
        </h2>

        <ul class="archive-page__list">

          {% for post in year.items %}

            <li class="archive-page__item">

              <a class="archive-page__link"
                 href="{{ post.url | relative_url | escape }}">
                {{ post.title | escape }}
              </a>

              <time class="archive-page__date"
                    datetime="{{ post.date | date_to_xmlschema }}">
                {{ post.date | date: "%Y.%m.%d" }}
              </time>

            </li>

          {% endfor %}

        </ul>

      </section>

    {% endfor %}

  {% else %}

    <p class="archive-page__empty">
      아직 등록된 게시글이 없어요.
    </p>

  {% endif %}

  <div class="archive-page__navigation">
    <a href="{{ '/' | relative_url }}">
      전체 카테고리 보기 ↗
    </a>
  </div>

</div>

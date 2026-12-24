# busimm3318.github.io

**Dongsu Shim** (Inha University · Aerospace Engineering / Mathematics)의 학술 블로그 및 연구 포트폴리오 저장소입니다.  
**Jekyll Minimal Mistakes (`4.28.1`)** 테마로 구성되어 있으며 GitHub Actions를 통해 자동 빌드·배포됩니다.

## 사이트 목적

1. **Projects (`/projects/`)**: 가볍게 제작·배포한 오픈소스 프로젝트 소개 (`Markov-K-means`, `BLURD-ToMATo` 등)
2. **Notes (`/notes/`)**: 김종한 교수님 연구실에서 읽는 논문과 수학·공학 교재의 영문 정리 및 생각 기록 (논문 영작 연습 겸용)
3. **Publications (`/publications/`)**: 추후 투고·게재되는 논문 아카이브 및 BibTeX 관리

## 스킨 변경 방법

`_config.yml`의 한 줄만 바꾸고 push 하면 즉시 반영됩니다:

```yaml
minimal_mistakes_skin: "air" # "default", "air", "aqua", "contrast", "dark", "dirt", "mint", "plum", "sunrise", "catppuccin_latte", "catppuccin_mocha"
```

## 새 글 작성

`_posts/YYYY-MM-DD-slug.md` 형식으로 작성하세요.

- **프로젝트 소개 글**: `categories: [Project Notes]`
- **논문 정리 글**: `categories: [Paper Notes]` (`_posts/2026-12-24-paper-note-template.md` 참고)
- **교재 정리 글**: `categories: [Textbook Notes]`

정리/정의/증명 박스 예시:

```html
<div class="academic-box theorem">
  <span class="academic-box-title">Theorem 1</span>
  Statement with inline math $x \in \mathbb{R}^n$.
</div>
```

## 로컬 미리보기

```bash
bundle install
bundle exec jekyll serve --livereload
```

## 선택 사항: 댓글(Giscus) 및 프로필 사진

- **프로필 사진**: `assets/images/profile.jpg` 추가 후 `_config.yml`의 `author.avatar` 주석 해제
- **댓글**: 저장소 Discussions 활성화 후 [giscus.app](https://giscus.app)에서 `repo_id`, `category_id`를 발급받아 `_config.yml`의 `comments.provider: "giscus"` 설정

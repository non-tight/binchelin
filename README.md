# 빈슐랭

한 어린이가 고른 진짜 맛집. 초등학생 어린이 한 명이 직접 먹어 보고 메모한 식당을 소개하는 사이트입니다.

- 사이트: https://non-tight.github.io/binchelin/
- 맛집 추가하는 법: [맛집-추가하는-법.md](맛집-추가하는-법.md)

GitHub Pages(Jekyll)로 만들어져 있어서, 파일을 고쳐 저장하면 사이트가 자동으로 다시 만들어집니다.
진행 상황은 저장소의 **Actions** 탭에서 `pages build and deployment` 항목으로 볼 수 있어요(초록 체크가 뜨면 반영 완료).

## 폴더 안내

| 위치 | 내용 |
|---|---|
| `_restaurants/` | 맛집 하나당 파일 하나 (`0001.md` → `/r/0001/`) |
| `_posts/` | 새 소식 |
| `assets/photos/` | 맛집 사진 |
| `about.md` | 빈슐랭 이야기(소개) |
| `_config.yml` | 사이트 이름, 아이 별명 등 기본 설정 |

## 내 컴퓨터에서 미리 보기 (선택)

```
bundle install
bundle exec jekyll serve
```

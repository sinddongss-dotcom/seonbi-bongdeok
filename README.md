# 선비꼬마김밥 봉덕점 소개 페이지

Hugo로 만든 가게 소개 페이지입니다. GitHub Pages로 공개하는 것을 목표로 합니다.

## 공개 전 확인 필요

아래 정보는 아직 확정되지 않아 페이지에 표시하지 않았습니다. `hugo.toml`의 `[params]`에 채우면 자동으로 표시됩니다.

- 정확한 주소
- 전화번호
- 영업시간·휴무일
- 메뉴와 현재 가격
- 단체주문 가능 여부, 최소 수량, 예약 방법
- 가게·메뉴 사진

## 로컬 실행

```bash
hugo server
```

## 배포

`.github/workflows/hugo.yaml`이 GitHub Pages 배포를 담당합니다.
저장소 Settings → Pages → Source를 **GitHub Actions**로 설정해야 합니다.

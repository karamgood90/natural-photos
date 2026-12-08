# natural-photos

무료 자연 사진 1,500장 (Unsplash License). FlutterFlow 앱 **Natural**의 휴식 배경 이미지용입니다.

## 서빙 URL

```
https://karamgood90.github.io/natural-photos/1.jpg
https://karamgood90.github.io/natural-photos/2.jpg
... 
https://karamgood90.github.io/natural-photos/1500.jpg
```

파일 이름은 **0 패딩 없이** `1.jpg` ~ `1500.jpg` 입니다.
FlutterFlow에서 `Random Integer(1, 1500)` → `Combine Text` 로
`https://karamgood90.github.io/natural-photos/` + 번호 + `.jpg` 를 만들면 바로 사용할 수 있습니다.

## 구성

- 크기: 1080px 폭, JPEG (q=80). 원본은 Unsplash `images.unsplash.com`.
- `index.json`: 각 번호의 원본 이미지 URL, 설명(영문 캡션), 파일 크기.
- 총 1,500장, 약 298MB.
- `1.jpg` ~ `300.jpg` 는 1차 업로드분, `301.jpg` ~ `1500.jpg` 는 2차 확장분입니다.
- 중복 없음: 1,500장 모두 서로 다른 사진이며, 기존 300장과도 겹치지 않습니다.

## 라이선스

[Unsplash License](https://unsplash.com/license) — 상업적/비상업적 사용 모두 무료, 출처 표기 필수 아님(권장).
사진 목록은 HuggingFace 데이터셋 [`1aurent/unsplash-lite-palette`](https://huggingface.co/datasets/1aurent/unsplash-lite-palette)에서
산·호수·숲·바다·일몰·계곡·별밤 등 자연/풍경 사진만 골라 내려받았습니다.

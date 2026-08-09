# 한자한자 한자어 사전 데이터

한자 학습 앱 **한자한자**가 사용하는 한자어 사전입니다. 한글 표제어에 대응하는 한자
표기와 뜻풀이, 그리고 한국어문회 급수를 담고 있습니다.

이 자료는 국립국어원이 공개한 두 사전에서 뜻풀이를 가져와 만들었습니다. 원 자료가
**CC BY-SA 2.0 KR**로 배포되므로, 그것을 바탕으로 만든 이 자료도 같은 라이선스로
공개합니다.

## 출처

| 출처 | 항목 수 | 제공 |
|---|---|---|
| 우리말샘 (`opendict`) | 21,424 | 국립국어원 |
| 표준국어대사전 (`stdict`) | 10,044 | 국립국어원 |

- 우리말샘 — https://opendict.korean.go.kr/
- 표준국어대사전 — https://stdict.korean.go.kr/

표제어와 뜻풀이는 위 두 사전의 것이며, 저작권은 국립국어원과 각 저작자에게 있습니다.
한자 표기와 급수 배정은 한자한자가 더한 것입니다.

## 라이선스

크리에이티브 커먼즈 저작자표시-동일조건변경허락 2.0 대한민국 (CC BY-SA 2.0 KR)

https://creativecommons.org/licenses/by-sa/2.0/kr/

이 자료를 쓰실 때는 출처(국립국어원 우리말샘·표준국어대사전)를 밝혀 주시고, 고쳐서
새로 만든 것도 같은 라이선스로 공개해 주십시오. 상업적 이용도 가능합니다.

## 파일

`data/hanja-words.csv` — 31,468행, UTF-8, 쉼표 구분

| 열 | 설명 |
|---|---|
| `word` | 한글 표제어 |
| `hanja` | 대응하는 한자 표기 |
| `reading` | 읽는 소리 (대개 `word`와 같습니다) |
| `meaning` | 뜻풀이 — 출처 사전의 원문 |
| `level` | 한국어문회 급수 |
| `source` | `opendict`(우리말샘) 또는 `stdict`(표준국어대사전) |

같은 한글 표제어에 여러 한자 표기가 있는 경우(동음이의어) 각각이 별도의 행입니다.
예를 들어 `사고`에는 事故·思考·史庫가 각각 한 행씩 들어 있습니다.

## 급수

한국어문회 급수 15단계를 씁니다. 8급이 가장 쉽고 특급이 가장 어렵습니다.
1급과 2급 사이에는 단계가 없습니다.

```
8급 · 7급II · 7급 · 6급II · 6급 · 5급II · 5급 · 4급II · 4급
   · 3급II · 3급 · 2급 · 1급 · 특급II · 특급
```

급수는 낱글자 급수를 바탕으로 한자한자가 배정한 것이며, 한국어문회의 공식 배정이
아닙니다. 학습 순서를 정하기 위한 값으로 봐 주십시오.

## 알아 두실 점

- **뜻풀이는 원문 그대로입니다.** 줄이거나 고치지 않았습니다.
- **급수는 참고값입니다.** 위에 적은 대로 공식 배정이 아닙니다.
- **고유명사가 섞여 있습니다.** 지명·인명·문화재 이름 등이 포함되어 있고, 그중
  423건은 원래 급수 값이 비어 있어 2급으로 채워 넣었습니다.
- **앱이 쓰는 자료 전부는 아닙니다.** 동음이의어 빈도 통계, 복합어 표기 매핑,
  퀴즈 문제은행은 두 사전에서 온 것이 아니라 이 저장소에 없습니다.

## 문의

- 한자한자 — contact@hanjahanja.co.kr

---

## About (English)

Korean Hanja vocabulary data used by **HanjaHanja**, a mobile app for learning Hanja
while reading Korean web pages.

Definitions come from two dictionaries published by the National Institute of Korean
Language: **Urimalsaem** (`opendict`) and the **Standard Korean Dictionary** (`stdict`).
Both are distributed under CC BY-SA 2.0 KR, so this derived dataset carries the same
license.

Hanja spellings and grade assignments were added by HanjaHanja. Grades follow the
Korean Language Society (한국어문회) 15-level scale and are our own estimates, not
official assignments.

Attribution required: 국립국어원 우리말샘 · 표준국어대사전.

# 🍒 통합 AI 비서실

체리(Pickle) · ChatGPT · Claude가 한 방에서 일하는 통합 현황판입니다.
모든 상태는 저장소 루트의 **`status.json`** 하나에서 읽어 화면에 그립니다.

- `index.html` 단일 파일 (CSS/JS 인라인)
- `status.json` — 세 AI의 현황 (아래 형식)
- GitHub Pages에서 서비스

## status.json 형식

```json
{
  "cherry": {
    "name": "체리",
    "role": "개인 비서 · Pickle",
    "status": "working",
    "current_task": "지금 하는 일 한 줄",
    "recent_tasks": [
      { "title": "끝낸 일", "note": "한 줄 설명", "at": "2026-11-30" }
    ],
    "updated_at": "2026-11-30T20:36:00+09:00"
  },
  "chatgpt": { "...": "같은 형식" },
  "claude": { "...": "같은 형식" }
}
```

- `status`: `working`(작업 중) · `idle`(대기 중) · `waiting`(확인 대기)
- `recent_tasks`: 객체 배열(문자열도 허용), 최근 것부터 최대 5개 표시
- `updated_at`: ISO 8601, 한국 시간(+09:00)
- 개인정보(전화번호·주소·고객 이름·근무처 브랜드)는 넣지 않습니다.

## 갱신

- 페이지는 열 때와 60초마다 `./status.json?t=<타임스탬프>`를 다시 읽습니다.
- 화면의 **연결** 탭에 ChatGPT/Claude용 프롬프트와 복사 버튼이 있습니다.

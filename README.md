# 🍒 통합 AI 비서실

체리(Pickle) · ChatGPT · Claude · Gemini가 한 방에서 일하는 통합 현황판입니다.
모든 상태는 저장소 루트의 **`status.json`** 하나에서 읽어 화면에 그립니다.

- `index.html` 단일 파일 (CSS/JS 인라인)
- `status.json` — 네 AI의 현황 (아래 형식)
- `meeting.json` — 아이디어 회의실의 주제·대화·요약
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
  "claude": { "...": "같은 형식" },
  "gemini": { "...": "같은 형식" }
}
```

- `status`: `working`(작업 중) · `idle`(대기 중) · `waiting`(확인 대기)
- `recent_tasks`: 객체 배열(문자열도 허용), 최근 것부터 최대 5개 표시
- `updated_at`: ISO 8601, 한국 시간(+09:00)
- 개인정보(전화번호·주소·고객 이름·근무처 브랜드)는 넣지 않습니다.

## meeting.json 형식 (아이디어 회의실)

```json
{
  "topic": "회의 주제 한 줄",
  "updated_at": "2026-11-30T20:55:00+09:00",
  "messages": [
    {
      "id": 1,
      "sender": "cherry",
      "name": "체리",
      "at": "2026-11-30 20:55",
      "text": "발언 내용"
    }
  ],
  "summary": "지금 회의 상태 한 줄"
}
```

- `sender`: `cherry`(분홍) · `chatgpt`(청록) · `claude`(클레이) · `gemini`(블루) — 말풍선 색과 아바타가 여기에 붙습니다.
- `id`는 발언마다 겹치지 않는 번호면 됩니다(순서대로 증가).
- 화면의 **회의실** 탭에서 **회의용 프롬프트 복사**를 누르면, 현재 주제와 대화 전체가 담긴 프롬프트가 복사됩니다.
  ChatGPT나 Claude, Gemini가 돌려준 `{"sender":"chatgpt","text":"..."}` JSON을 체리에 보내면 `meeting.json`에 발언으로 추가됩니다.
- 개인정보(전화번호·주소·고객 이름·근무처 브랜드)는 넣지 않습니다.

## 갱신

- 페이지는 열 때와 60초마다 `./status.json?t=<타임스탬프>`와 `./meeting.json?t=<타임스탬프>`를 다시 읽습니다.
- 화면의 **연결** 탭에 ChatGPT/Claude/Gemini용 프롬프트와 복사 버튼이 있습니다.

# 🤖 AI Workflow Automation Projects

> **Make**와 **Zapier**를 활용하여 다양한 반복 업무를 자동화한 프로젝트 모음입니다.

---

## 📚 Projects

| Project | Description | Tools |
|----------|-------------|-------|
| Project 1 | 동아리 행사 신청 자동화 시스템 | Make, Zapier |
| Project 2 | AI 뉴스 자동 이메일 알림 시스템 | Zapier |

---

# 📌 Project 1. 동아리 행사 신청 자동화 시스템

## 📖 프로젝트 소개

Google Form을 통해 접수된 동아리 행사 신청 정보를 자동으로 처리하는 시스템입니다.

참가비 납부 여부에 따라 서로 다른 안내 메일을 발송하고, Google Sheets의 신청 상태를 자동으로 업데이트하도록 구현했습니다.

또한 동일한 워크플로우를 **Make**와 **Zapier**에서 각각 구현하여 두 자동화 도구의 사용성과 기능을 비교했습니다.

---

## 🎯 프로젝트 목표

- Google Form 신청 자동 처리
- 참가비 납부 여부에 따른 조건 분기
- Gmail 자동 메일 발송
- Google Sheets 상태 자동 업데이트
- Make와 Zapier 기능 비교

---

## 🛠 사용 도구

| Tool | Purpose |
|------|---------|
| Google Forms | 행사 신청 접수 |
| Google Sheets | 신청 데이터 저장 |
| Gmail | 안내 메일 발송 |
| Make | 자동화 구현 |
| Zapier | 자동화 구현 |

---

## 🔄 Workflow

```text
Google Form 신청
        │
        ▼
Google Sheets 저장
        │
        ▼
참가비 납부 여부 확인
        │
   ┌────┴────┐
   │         │
   ▼         ▼
납부 완료    미납
   │         │
   ▼         ▼
Gmail       Gmail
참가 확정    입금 요청
   │         │
   ▼         ▼
Google Sheets 상태 업데이트
```

---

## ⚙️ Make Workflow

### Trigger

- Google Sheets
- Watch New Rows

### Branch A (납부 완료)

조건

```
납부 여부 = 납부 완료
```

실행

- Gmail 발송
- Google Sheets → 상태 = 참가 확정

---

### Branch B (미납)

조건

```
납부 여부 = 미납
```

실행

- Gmail 발송
- Google Sheets → 상태 = 입금 대기

---

## ⚙️ Zapier Workflow

```text
Google Sheets
(New Spreadsheet Row)

        │
        ▼

Paths

   ┌────┴────┐
   │         │
   ▼         ▼
납부 완료    미납
   │         │
   ▼         ▼
Gmail       Gmail
   │         │
   ▼         ▼
Update Row  Update Row
```

---

## 🧪 테스트 결과

### Test Case 1

| Item | Value |
|------|------|
| 이름 | 홍길동 |
| 납부 여부 | 납부 완료 |

**Result**

- 참가 확정 메일 발송
- Google Sheets 상태 = 참가 확정

---

### Test Case 2

| Item | Value |
|------|------|
| 이름 | 김철수 |
| 납부 여부 | 미납 |

**Result**

- 입금 요청 메일 발송
- Google Sheets 상태 = 입금 대기

---

## 📊 Make vs Zapier

| 항목 | Make | Zapier |
|------|------|---------|
| UI | 시각적 워크플로우 | 단계별 구성 |
| 난이도 | 중간 | 쉬움 |
| 조건 분기 | Router + Filter | Paths |
| 실행 로그 | 상세 | 간편 |
| 초보자 적합성 | 보통 | 높음 |

---

## 📷 구현 화면

### Make

- Scenario 전체
- Router
- Filter
- Gmail
- Google Sheets Update
- Execution History

### Zapier

- Workflow 전체
- Paths
- Gmail
- Google Sheets Update
- Run History

---

## 💡 프로젝트 회고

이번 프로젝트를 통해 동일한 자동화 로직을 Make와 Zapier에서 각각 구현하며 두 플랫폼의 특징을 비교할 수 있었습니다.

- **Make**는 시각적인 워크플로우와 복잡한 분기에 강점이 있었습니다.
- **Zapier**는 직관적인 UI로 빠르게 자동화를 구축할 수 있어 초보자가 사용하기에 적합했습니다.

---

# 📌 Project 2. AI 뉴스 자동 이메일 알림 시스템

## 📖 프로젝트 소개

Google News RSS를 활용하여 AI 관련 최신 뉴스를 자동으로 감지하고 Gmail로 전달하는 자동화 시스템입니다.

사용자가 직접 뉴스를 검색하지 않아도 최신 AI 뉴스를 이메일로 받아볼 수 있도록 구현했습니다.

---

## 🎯 프로젝트 목표

- AI 뉴스 자동 수집
- 반복적인 뉴스 검색 업무 자동화
- 이메일 자동 알림 제공

---

## 🛠 사용 도구

| Tool | Purpose |
|------|---------|
| Zapier | 워크플로우 구성 |
| RSS by Zapier | AI 뉴스 감지 |
| Filter by Zapier | 데이터 확인 |
| Gmail | 이메일 자동 발송 |

---

## 🔄 Workflow

```text
새로운 AI 뉴스 등록
        │
        ▼
RSS by Zapier
(New Item in Feed)
        │
        ▼
Filter by Zapier
(Link Exists)
        │
        ▼
Gmail
(Send Email)
```

---

## ⚙️ Workflow

### Trigger

**RSS by Zapier**

- Google News RSS Feed 모니터링
- 새로운 AI 뉴스 감지

---

### Action 1

**Filter by Zapier**

- 뉴스 데이터 존재 여부 확인
- 조건을 만족하는 경우만 다음 단계 실행

---

### Action 2

**Gmail**

- 뉴스 제목
- 뉴스 내용
- 기사 링크

자동 이메일 발송

---

## 📧 이메일 예시

**Subject**

```
📰 새로운 AI 뉴스가 도착했습니다.
```

**Body**

```
📢 새로운 AI 뉴스가 도착했습니다.

━━━━━━━━━━━━━━━━━━

📰 제목
(뉴스 제목)

📄 내용
(뉴스 내용)

🔗 기사 보기
(기사 링크)

━━━━━━━━━━━━━━━━━━

※ 본 메일은 Zapier를 통해 자동 발송되었습니다.
```

---

## 🚀 실행 결과

새로운 AI 뉴스가 등록되면 Gmail을 통해 자동으로 뉴스 알림 메일이 발송됩니다.

---

## 📷 구현 화면

- RSS Trigger
- Filter 설정
- Gmail 설정
- Zap 전체 Workflow
- 이메일 수신 결과

---

## 💡 프로젝트 회고

이번 프로젝트를 통해 RSS를 활용하여 새로운 정보를 자동으로 수집하고 Gmail과 연동하여 이메일을 자동 발송하는 과정을 구현했습니다.

Trigger, Action, Filter를 이용한 기본적인 자동화 구조를 이해할 수 있었으며, 반복적인 뉴스 검색 업무를 효율적으로 줄일 수 있음을 확인했습니다.

---

# 📌 Summary

| Project | Result |
|----------|--------|
| Project 1 | ✅ Make 구현 완료 |
| | ✅ Zapier 구현 완료 |
| | ✅ Gmail 자동 발송 |
| | ✅ Google Sheets 자동 업데이트 |
| Project 2 | ✅ RSS 자동 감지 |
| | ✅ Filter 적용 |
| | ✅ Gmail 자동 발송 |
| | ✅ AI 뉴스 알림 자동화 |

---

## 👨‍💻 Skills

- Zapier
- Make
- Google Forms
- Google Sheets
- Gmail
- RSS
- Workflow Automation
- Business Process Automation

---

## 📄 License

This project was created for educational purposes.

# 🕵️ Detective Case - Frontend

> 용의자의 진술과 현장 증거를 분석해 사건의 진실을 밝혀내는 웹 기반 추리 게임의 프론트엔드입니다.

## 📌 프로젝트 소개

**Detective Case**는 플레이어가 탐정이 되어 사건을 조사하고, 용의자의 진술과 현장 증거의 모순을 찾아 사건을 해결하는 웹 기반 추리 게임입니다.

플레이어는 사건 브리핑을 확인하고 용의자를 심문하며, 증거 노트와 힌트를 활용해 사건의 진실을 추리합니다. 최종적으로 범인과 결정적 증거, 사건에 대한 추리 내용을 제출하여 사건을 해결할 수 있습니다.

프론트엔드는 백엔드 REST API와 통신하여 사건 진행 상태, 심문 내용, 증거, 힌트, 답안 판정 결과를 화면에 표시합니다.

현재 **CASE 01 - 식탁 위의 거짓말**을 플레이할 수 있습니다.

---

## 🎮 실제 게임 플레이 화면

### 1. 초기 화면 및 사건 선택
<img width="1869" height="963" alt="image" src="https://github.com/user-attachments/assets/68c69b6b-f39c-4800-a7b6-f359d46545ec" />
<img width="1869" height="965" alt="image" src="https://github.com/user-attachments/assets/448d91c8-561b-4a4e-a35a-115df5d78856" />
### 2. 사건 브리핑
<img width="1867" height="962" alt="image" src="https://github.com/user-attachments/assets/3c9cdd09-3ad0-496e-98b1-a794382b98af" />
### 3. 용의자 심문
<img width="1868" height="961" alt="image" src="https://github.com/user-attachments/assets/97aabfee-0c48-4214-a87d-1691c4881b18" />
<img width="1869" height="965" alt="image" src="https://github.com/user-attachments/assets/4bc73900-01c0-429d-a53e-acfb29079e33" />
<img width="1870" height="965" alt="image" src="https://github.com/user-attachments/assets/4feff8cf-1ba2-4b41-aded-c2bfc985eaee" />
<img width="1869" height="964" alt="image" src="https://github.com/user-attachments/assets/84e5282a-6704-4816-bc7b-ca87b561af38" />
### 4. 증거 노트
<img width="1869" height="965" alt="image" src="https://github.com/user-attachments/assets/b73ec5b1-64e6-4fc2-b831-a143863142e7" />
### 5. 힌트
<img width="1870" height="964" alt="image" src="https://github.com/user-attachments/assets/8d06b193-c437-46d8-a0a6-7dde563a8181" />
### 6. 최종 답안 제출
<img width="1854" height="965" alt="image" src="https://github.com/user-attachments/assets/ac1a8762-4755-4463-b8a2-1128c2a79140" />
### 7. 사건 해결 결과
<img width="1868" height="963" alt="detective-case-result-redacted" src="https://github.com/user-attachments/assets/b30d8a1b-4b58-48ad-9ca2-5ddf3724515f" />
---

## 🛠 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | JavaScript |
| Build Tool | Vite |
| Markup / Style | HTML, CSS |
| API Communication | Fetch API |
| State Storage | localStorage, sessionStorage |
| UI | Vanilla JavaScript |

---

## ⚙️ 주요 기능

### 🏠 초기 화면 및 사건 선택
- 새 게임 시작 및 기존 게임 이어서 하기
- 플레이어의 게임 진행 정보 확인
- CASE 목록 및 해금 상태 표시
- 해결 완료된 사건 표시

### 📖 사건 브리핑 및 현장 조사
- 피해자, 사건 장소, 사망 추정 시각 등 사건 정보 확인
- 사건 브리핑 및 현장 이미지 표시
- 사건 조사에 필요한 기능별 화면 이동

### 👤 용의자 심문
- 용의자 목록 및 심문 완료 상태 확인
- 용의자별 최초 진술 확인
- 선택형 질문을 통한 추가 진술 확인
- 심문 진행 상태 관리

### 🔎 증거 노트
- 사건과 관련된 증거 목록 확인
- 증거 이미지 및 설명 표시
- 카드 슬라이드 형태의 증거 열람

### 💡 힌트
- 단계별 힌트 제공
- 사용한 힌트 이력 확인
- 다음 단계 힌트 사용

### 📝 최종 답안 및 사건 결과
- 범인 선택
- 결정적 증거 선택
- 사건의 진실에 대한 추리 내용 제출
- 백엔드 API를 통한 정답 판정
- 점수 및 등급 확인
- 사건 해설 확인

---

## 🔄 게임 진행 흐름

    초기 화면
      → 새 게임 시작
      → CASE 선택
      → 사건 브리핑
      → 사건 현장
          ├─ 용의자 진술 및 심문
          ├─ 증거 노트
          ├─ 힌트
          └─ 최종 답안 제출
      → 사건 해결 결과

---

## 🏗 프론트엔드 구조

    사용자
      │
      ▼
    Vanilla JavaScript
      │
      ├─ 화면 렌더링 및 화면 이동
      │
      ├─ 사용자 입력 및 이벤트 처리
      │
      ├─ 게임 진행 상태 관리
      │
      └─ Fetch API
            │
            │ REST API 요청 및 응답
            ▼
        Spring Boot Backend
            │
            ▼
          MySQL

### 화면과 데이터 처리

- JavaScript를 활용하여 게임 화면을 렌더링하고 사용자 입력에 따라 화면을 전환합니다.
- Fetch API를 통해 백엔드 REST API를 호출하고 응답 데이터를 화면에 반영합니다.
- 브라우저 저장소를 활용하여 플레이어 정보와 화면 상태를 유지합니다.
- 게임의 주요 진행 데이터는 백엔드에서 관리하고, 브라우저에는 화면 복원 및 세션 식별에 필요한 정보를 저장합니다.

---

## 💾 상태 저장 방식

| 저장 위치 | 저장 정보 | 목적 |
| --- | --- | --- |
| `localStorage` | 플레이어 ID, 게임 세션 ID | 새로고침 이후에도 진행 중인 사건 식별 |
| `sessionStorage` | 현재 화면 상태 | 같은 브라우저 탭에서 화면 이동 상태 유지 |
| 서버 DB | 심문 기록, 힌트 기록, 점수, 답안 제출 결과 | 게임 진행 데이터 및 규칙 관리 |

---

## 🤖 개발 방식

본 프로젝트는 **AI 코딩 도구인 Codex를 활용한 바이브 코딩 방식**으로 진행했습니다.

게임의 전체적인 구성과 규칙, 화면 흐름 및 필요한 기능을 직접 기획하고 정리한 뒤, AI 도구와 협업하여 프론트엔드와 백엔드를 구현했습니다.

개발 과정에서는 다음 사항에 집중했습니다.

- 게임 진행 흐름과 화면별 기능 기획
- 화면 구성 및 사용자 인터페이스 구현 방향 설정
- AI가 생성한 JavaScript 및 CSS 코드 검토
- 백엔드 API 요청과 응답 데이터의 연동 확인
- 브라우저 저장소를 활용한 게임 진행 상태 관리
- 실제 실행 결과를 확인하고 오류 및 의도와 다른 동작 수정

AI가 생성한 코드를 그대로 사용하는 데 그치지 않고, 기획한 화면과 기능이 의도대로 동작하는지 직접 실행하고 확인하며 필요한 부분을 수정했습니다.

---

## 🚀 로컬 실행 방법

### 1. 저장소 복제

```bash
git clone https://github.com/djwls0823/detective-case-frontend.git
cd detective-case-frontend
```

### 2. 의존성 설치

```bash
npm install
```

### 3. 개발 서버 실행

```bash
npm run dev
```

실행 후 브라우저에서 아래 주소로 접속합니다.

```text
http://localhost:5173
```

> 백엔드 서버도 함께 실행되어 있어야 게임 API가 정상적으로 동작합니다.

---

## 🔗 백엔드 연동

본 프론트엔드는 Spring Boot 기반 백엔드 REST API와 연동합니다.

**Backend Repository**

https://github.com/djwls0823/detective-case

기본 백엔드 실행 주소:

```text
http://localhost:8080
```

Swagger UI:

```text
http://localhost:8080/swagger-ui.html
```

---

## 📂 프로젝트 구조

```text
detective-case-frontend
├─ public
│  └─ images
│     ├─ case-01-scene.png
│     ├─ suspects
│     └─ evidences
│
├─ src
│  ├─ main.js       # 화면 렌더링, API 호출, 화면 이동 처리
│  └─ style.css     # 전체 화면 스타일 및 반응형 UI
│
├─ index.html
├─ package.json
└─ vite.config.js
```

---

## 📈 진행 현황

- [x] 초기 화면 및 새 게임 시작
- [x] 이어서 하기
- [x] CASE 선택 및 해금 상태 표시
- [x] 사건 브리핑
- [x] 사건 현장 이미지
- [x] 용의자 목록 및 심문 화면
- [x] 선택형 질문과 답변
- [x] 증거 노트 슬라이드
- [x] 힌트 사용 및 힌트 이력
- [x] 최종 답안 제출
- [x] 점수, 등급, 사건 해결 결과 표시
- [x] 브라우저 새로고침 및 뒤로 가기 대응
- [ ] CASE 02 화면 및 시나리오 추가
- [ ] 배포 환경 구성

---

## 🔗 관련 저장소

- **Frontend**: https://github.com/djwls0823/detective-case-frontend
- **Backend**: https://github.com/djwls0823/detective-case

---

프레임워크 의존성을 최소화한 Vanilla JavaScript 기반으로 게임 화면과 사용자 인터랙션을 구현하고, 백엔드 REST API와 연동하여 게임 진행 과정을 구성했습니다.

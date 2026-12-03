# 배서연 | Backend · AI

서울여자대학교 소프트웨어융합학과 (2027.02 졸업 예정)
FastAPI 서버 구축, DB 설계, 비전 모델(YOLO·OCR) 서빙을 주로 다룹니다.

📧 bsy52823@swu.ac.kr

<br>

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Backend | Python, FastAPI, PHP |
| Database | SQLite, MySQL |
| AI / Vision | Ultralytics YOLO, PaddleOCR, OpenCV, pandas |
| Frontend / App | React, TypeScript, Kotlin, Java (Android) |
| DevOps | Docker, GitHub Actions, Hugging Face Spaces |

<br>

## 📌 Projects

### 💊 [인터메디 (InterMedi)](https://github.com/Project-Intermedi/intermedi) — AI 기반 병원 진료 처방전 해석기
`졸업작품 II` `2026.2학기` `2인 팀` `Backend · AI`

처방전·약봉투 사진으로 약을 등록하고, 여러 병원 처방을 합쳐 교차 대조해 DUR 7종 위험을 알려주는 서비스

- FastAPI 서버, OCR 인식(PaddleOCR), 제품코드 조회와 이름 유사도 매칭으로 약품 식별
- DUR 대조 엔진, 허가사항을 쉬운 말로 바꾸는 모듈, SQLite DB 설계
- 약품명 정답 도달률 **99.1%** · 위험 없는 조합에서 오검출 **0건** · 쉬운 말 생성률 **97.4%**
- DUR 데이터 중복 구조 압축 (790,684건 → 성분 쌍 346개)
- 🎬 [시연 영상](https://youtube.com/shorts/FrqCA2PG9XI?feature=share)

### 👕 [Laundry Care](https://github.com/bsy52823/ai-laundry-guide) — AI 의류 분석 기반 스마트 세탁 가이드
`졸업작품 I` `2026.1학기` `3인 팀` `Backend · AI` `학술논문 게재`

의류 사진과 세탁 라벨을 분석해 맞춤형 세탁 방법을 안내하는 서비스

- FastAPI 서버 구축과 DB 설계, YOLO11s 세탁 기호 탐지 모델 개발 (KS K 0021 기준 15개 클래스)
- 여러 모델을 이어서 추론할 때 생기던 타임아웃을 비동기 처리로 해결
- GitHub Actions → Docker → Hugging Face 배포 파이프라인
- 세탁 기호 탐지 mAP@50 **0.9563** · 의류 분류 정확도 **95.57%**
- 🎬 [시연 영상](https://youtu.be/vD84aKCkvto)

### 🎓 [Univ-Us](https://github.com/bsy52823/GURU2_34) — 대학생 학습·일정 관리 앱
`2025 겨울 GURU2` `3인 팀` `Frontend`

- Kotlin, SQLite 기반 Android 앱 (시간표, 과제 D-Day, 달력, 집중 타이머)
- 🎬 [시연 영상](https://youtu.be/wRPM7JEclQ8)

### 🎬 MovieTime — 영화 예매 서비스 ([Web](https://github.com/bsy52823/movietime_web) · [Android](https://github.com/bsy52823/movietime_android))
`2025.2학기` `개인`

- Web: PHP, MySQL 기반 회원·영화 검색·좌석 선택·예매 기능
- Android: Java 기반으로 같은 서비스를 앱으로 구현

<br>

## 📄 Publication

**다중 비전 모델 기반 스마트 세탁 가이드 시스템**
김소연, 배서연, 조수연, 엄성용(교신저자)
2026 전자·반도체·인공지능 학술대회 논문집, pp.111-112

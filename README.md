# 공동주택 통합관리 시스템

그룹웨어와 AI를 결합한 웹 기반 공동주택 관리 시스템입니다. 대덕인재개발원 [K-디지털] 과정 최종 프로젝트(2023.07)로 만들었습니다.

- **입주민**: 관리비 조회·비교, 공지, 일정, 투표, 커뮤니티, AI 추천(맛집·중고장터·도서), 공용시설 이용내역, 방문차량 예약
- **관리사무소**: 관리비·검침, 커뮤니티 관리, 전자결재·사내 메일·채팅 그룹웨어, 일정 관리

## 맡은 일 (팀장, PL·DA)

- 요구사항 분석부터 개념·논리·물리 DB 설계 전담 ([ERD](https://www.erdcloud.com/d/WT75EFz3riDLFv9mL))
- 전자결재(결재선·참조·전결), 계층형 댓글, 공통코드, 첨부파일 공통 구조 설계
- TensorFlow·Keras 추천 기능 3종 (맛집, 중고장터 게시물, 도서)
- WebSocket 실시간 댓글 알림과 직원 간 1:1 채팅
- Kakao Map API 우리동네 게시판, Chart.js AI 추천 현황 화면
- MediaPipe 골프 스윙 분석 Flask 서버 연동 ([golf](https://github.com/GMLRJS/golf))

## 기술

Java · Spring · Spring Security · MyBatis · Oracle · JSP · jQuery · WebSocket · TensorFlow · Flask · MediaPipe

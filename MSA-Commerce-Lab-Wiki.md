# MSA Commerce Lab Wiki

> 🏗️ **MSA Commerce Lab** 프로젝트의 기술 문서 및 의사결정 기록을 위한 Wiki입니다.

## 📚 목차

### 🏛️ 아키텍처
- [[아키텍처-개요|Architecture Overview]]
- [[시스템-구성도|System Architecture]]
- [[마이크로서비스-설계|Microservice Design]]

### 🔧 기술 스택
- [[기술-스택-개요|Tech Stack Overview]]
- [[Spring-Boot-설정|Spring Boot Configuration]]
- [[데이터베이스-설계|Database Design]]

### 📦 캐시 시스템
- [[Redis-구성|Redis Configuration]] - Redis 캐시 설정 및 구현
- [[캐시-전략|Cache Strategy]] - 캐시 전략 및 TTL 관리
- [[캐시-모니터링|Cache Monitoring]] - 캐시 성능 모니터링

### 🔄 코드 리뷰 및 개선
- [[PR-리뷰-대응|PR Review Responses]] - Pull Request 리뷰 피드백 및 대응
- [[코드-개선-기록|Code Improvement History]]
- [[리팩토링-가이드|Refactoring Guide]]

### 📝 기술 의사결정 기록 (ADR)
- [[ADR-001-Redis-Lettuce|ADR-001: Redis 클라이언트로 Lettuce 선택]]
- [[ADR-002-캐시-TTL|ADR-002: 통일된 30분 캐시 TTL 적용]]
- [[ADR-003-직렬화|ADR-003: GenericJackson2JsonRedisSerializer 사용]]

### 📖 개발 가이드
- [[개발-환경-설정|Development Setup]]
- [[코딩-컨벤션|Coding Convention]]
- [[테스트-가이드|Testing Guide]]
- [[배포-가이드|Deployment Guide]]

### 🚀 API 문서
- [[API-개요|API Overview]]
- [[상품-API|Product API]]
- [[주문-API|Order API]]
- [[결제-API|Payment API]]

### 🔍 트러블슈팅
- [[일반적인-문제해결|Common Issues]]
- [[성능-최적화|Performance Optimization]]
- [[디버깅-팁|Debugging Tips]]

---

## 🔗 빠른 링크

| 카테고리 | 링크 |
|---------|------|
| 프로젝트 저장소 | [GitHub Repository](https://github.com/f-lab-edu/msa-commerce-lab) |
| 이슈 트래커 | [Issues](https://github.com/f-lab-edu/msa-commerce-lab/issues) |
| Pull Requests | [PRs](https://github.com/f-lab-edu/msa-commerce-lab/pulls) |
| 프로젝트 보드 | [Project Board](https://github.com/f-lab-edu/msa-commerce-lab/projects) |

## 📊 프로젝트 현황

- **현재 버전**: v0.1.0-SNAPSHOT
- **주요 모듈**: 
  - `common` - 공통 설정 및 유틸리티
  - `monolith` - 모놀리스 애플리케이션
  - `product-service` - 상품 마이크로서비스
  - `order-service` - 주문 마이크로서비스

## 🤝 기여 방법

Wiki 수정이 필요한 경우:
1. 해당 페이지를 수정하거나 새 페이지를 생성합니다
2. 페이지 제목은 한글로, URL은 영문 또는 한글로 작성합니다
3. 목차(Home)에 새 페이지 링크를 추가합니다
4. 관련 페이지 간 상호 링크를 추가합니다

---

*최종 업데이트: 2024년*
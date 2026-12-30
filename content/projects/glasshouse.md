---
title: "GlassHouse CTF"
weight: 1
role: "보안 동아리 writeup · 4인 팀 · 팀장"
period: "2026.10 ~ 2026.12"
summary: "웹 서비스를 직접 만들어 취약점 문제를 출제하고, 동아리 5팀이 참가한 화이트박스 CTF까지 개최"
stack: ["Python", "Flask", "Jinja2", "Docker", "CTFd"]
links:
  - { label: "GitHub", url: "https://github.com/junguk03/Write_Up_GlassHouse" }
  - { label: "블로그 (대회 후기)", url: "https://blog.naver.com/jung_uk_/224525724454" }
  - { label: "블로그 (소개)", url: "https://blog.naver.com/jung_uk_/224449794694" }
---

## 개요

보안 동아리 writeup의 4명이 Flask로 신청·관리 서비스 'Glass House'의 정상 버전을 먼저 만들었습니다. 그다음 2명씩 A조와 B조로 나눠 서비스 사본에 취약점을 심은 문제를 출제하고, 상대 조와 바꿔 풀었습니다. 처음에는 원서 접수 서비스였고, 2026년 11월에 12월 내부 대회에 맞춰 크리스마스 파티 초대권 신청 컨셉으로 바꿨습니다. 모두 13문제를 만들었고, 그중 10문제로 12월 21일에 대회를 열었습니다.

- 소스는 공개하고 플래그만 비공개로 두는 **화이트박스** 방식
- Easy는 취약점 하나로, Medium은 두세 개를 엮어야 풀리도록 구성하고, 11월에 Hard 문제를 추가
- 문제마다 풀이 문서와 Python 익스플로잇을 정리
- 매주 출제 → 교환 → 풀이 → 블로그 기록 순서로 진행

## 맡은 일

- **팀장**: 조 운영, 화요일 풀이 모임 진행, 동아리 내부 대회 기획·운영과 결과 발표
- **정상 서비스**: 공통 레이아웃·컴포넌트·메인 화면
- **문서**: 팀 개발 가이드, CTF 규칙(출제·풀이 규칙, AI 사용 범위), 문제 제작·교환 절차
- **깃 관리**: main·develop에는 직접 push하지 않고 Pull Request로만 병합하는 규칙 운영
- **출제**: 대회 문제 records(Easy)와 ticket(Hard), 같은 조 팀원과 함께 deadline(Medium)
- **대회 준비**: 크리스마스 초대권 컨셉 전환, 공유 서버용 문제 정리, 내부 대회용 CTFd(3.8.9) 테마 제작

## 대회: GlassHouse Christmas CTF (2026-12-21)

동아리원 5팀(2인 1팀)이 3시간 동안 웹 10문제를 풀었습니다. 문제 소스를 모두 공개하는 화이트박스 방식이고, 점수는 CTFd로 관리했습니다.

| 난이도 | 문제 | 취약점 | 출제 | 해결 |
| --- | --- | --- | --- | --- |
| Easy | records | IDOR | A조 (본인) | 4팀 |
| Easy | portal | 쿠키 위조 | B조 | 4팀 |
| Easy | staff | SQL Injection | B조 | 4팀 |
| Easy | gift | 경로 조작 | B조 | 4팀 |
| Medium | party-desk | 비밀번호 재설정 절차 우회 | A조 | 2팀 |
| Medium | review | Mass Assignment | B조 | 2팀 |
| Medium | mirror | SSTI | B조 | 4팀 |
| Medium | deadline | Race Condition | A조 (공동) | 3팀 |
| Hard | ticket | 경로 조작 → 서명 위조 → pickle 역직렬화 | A조 (본인) | 1팀 |
| Hard | santa | IDOR → Mass Assignment → SSTI | A조 | 0팀 |

- 5팀 중 4팀이 점수를 냈고, 그 4팀은 Easy를 모두 풀었습니다.
- 직접 낸 Hard 문제 ticket은 1팀이 의도한 3단계 그대로 풀었습니다.
- santa는 review, mirror에서 풀린 취약점을 이어 붙인 문제인데 아무도 풀지 못했습니다. 따로는 풀 수 있는 취약점도 이어지면 훨씬 어려워진다는 것을 확인했습니다.
- 한 팀이 1시간 만에 Hard까지 풀어, 대회 중에 동아리 회장이 Bonus 2문제를 추가했습니다. 다음에는 힌트·감점 같은 운영 규칙을 미리 정해 공지하려고 합니다.
- 끝난 뒤 라이트업 26편을 CTFd 기록과 대조해 결과를 정리하고, 동아리 종강총회에서 발표했습니다.

## 지원 프로그램

수원대학교 IT 전공역량 강화 그룹활동 지원 프로그램에 선발되어(선발 8팀) 2026년 10월부터 12월까지 총 30시간 활동했고, 월별 보고서와 최종 보고서를 제출했습니다.

## 관련 글

- [대회 후기 — GlassHouse 웹 CTF 개최](https://blog.naver.com/jung_uk_/224525724454)
- [대회 서버 저장소 (CTFd 테마·설정·문제)](https://github.com/junguk03/GlassHouse_CTFd)

**출제**
- [02-idor](https://blog.naver.com/jung_uk_/224450522690)
- [03-bac](https://blog.naver.com/jung_uk_/224466626003)
- [04-XSS](https://blog.naver.com/jung_uk_/224467985924)

**풀이**
- [02-portal — base64 쿠키 하나로 심사위원이 되기](https://blog.naver.com/jung_uk_/224451361477)
- [03-mass_assignment](https://blog.naver.com/jung_uk_/224466642485)
- [04-SSTI](https://blog.naver.com/jung_uk_/224466518310)
- [05-sqli — 아이디 칸 하나로 심사위원 로그인](https://blog.naver.com/jung_uk_/224475910961)
- [05-download — 한 번만 지우는 필터를 ....// 로 넘기기](https://blog.naver.com/jung_uk_/224476003472)

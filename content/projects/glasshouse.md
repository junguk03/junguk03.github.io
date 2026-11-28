---
title: "GlassHouse CTF"
weight: 1
role: "보안 동아리 writeup · 4인 팀 · 팀장"
period: "2026.10 ~"
summary: "신청·관리 웹 서비스를 직접 만들고, 취약점을 심은 문제를 두 조가 바꿔 푸는 화이트박스 CTF"
stack: ["Python", "Flask", "Jinja2", "Docker", "CTFd"]
links:
  - { label: "GitHub", url: "https://github.com/junguk03/Write_Up_GlassHouse" }
  - { label: "소개 글", url: "https://blog.naver.com/jung_uk_/224449794694" }
---

## 개요

보안 동아리 writeup의 4명이 Flask로 신청·관리 서비스 'Glass House'의 정상 버전을 먼저 만들었습니다. 그다음 2명씩 A조와 B조로 나눠 서비스 사본에 취약점을 심은 문제를 출제하고, 상대 조와 바꿔 풉니다. 처음에는 원서 접수 서비스였고, 2026년 11월에 12월 내부 대회에 맞춰 크리스마스 파티 초대권 신청 컨셉으로 바꿨습니다.

- 소스는 공개하고 플래그만 비공개로 두는 **화이트박스** 방식
- Easy는 취약점 하나로, Medium은 두세 개를 엮어야 풀리도록 구성하고, 11월에 Hard 문제를 추가
- 문제마다 풀이 문서와 Python 익스플로잇을 정리
- 매주 출제 → 교환 → 풀이 → 블로그 기록 순서로 진행

## 맡은 일

- **팀장**: 조 운영, 화요일 풀이 모임 진행, 12월 동아리 내부 대회 기획
- **정상 서비스**: 공통 레이아웃·컴포넌트·메인 화면
- **문서**: 팀 개발 가이드, CTF 규칙(출제·풀이 규칙, AI 사용 범위), 문제 제작·교환 절차
- **깃 관리**: main·develop에는 직접 push하지 않고 Pull Request로만 병합하는 규칙 운영
- **출제**: A조 소속 (대회 문제 중 A조: 02-records, 03-party-desk, 05-deadline, 06-ticket, 06-santa)
- **대회 준비**: 크리스마스 초대권 컨셉 전환, 공유 서버용 문제 정리, 내부 대회용 CTFd(3.8.9) 테마 제작

## 문제 목록

12월 내부 대회에 쓰는 문제는 10개(Easy 4, Medium 4, Hard 2)이고, 대회에 쓰지 않는 문제가 3개 더 있습니다. 대회 전에 문제 이름에서 힌트를 없앴기 때문에, 문제별 유형은 대회가 끝난 뒤에 적습니다.

| 난이도 | 문제 | 출제 |
| --- | --- | --- |
| Easy | 02-records | A조 |
| Easy | 02-portal | B조 |
| Easy | 05-staff | B조 |
| Easy | 05-gift | B조 |
| Medium | 03-party-desk | A조 |
| Medium | 03-review | B조 |
| Medium | 04-mirror | B조 |
| Medium | 05-deadline | A조 |
| Hard | 06-ticket | A조 |
| Hard | 06-santa | A조 |

## 지원

수원대학교 IT 전공역량 강화를 위한 그룹활동 지원 프로그램에 선발되어 2026년 10월부터 12월까지 지원을 받으며 진행합니다.

## 관련 글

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

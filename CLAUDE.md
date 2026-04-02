# Stock Agent Analyzer — 세션 자동 로드 설정

이 폴더는 증권사 애널리스트 수준의 **멀티 에이전트 종목 분석 시스템**입니다.
세션 시작 시 아래 지침을 자동으로 적용합니다.

## 동작 방식

스킬(skill)은 사용하지 않습니다. 오케스트레이터 에이전트(`stock-analyst.md`)가 서브 에이전트들을 직접 호출하는 **순수 Agent / Sub-Agent 파이프라인**으로 동작합니다.

**트리거 키워드:** 종목 분석, 주식 분석, 종목 추천, 투자 분석, stock analysis, Top 종목, 매수 추천, 투자 의견, 목표 주가, 섹터 분석

분석 요청이 오면 `stock-analyst.md`를 **반드시 먼저** 읽고 파이프라인을 실행하세요.

## 에이전트 파일 위치

분석 요청 시 아래 파일들을 순서대로 읽어 파이프라인을 실행합니다:

```
stock-analyst.md           ← 오케스트레이터 (반드시 먼저 읽을 것)
fundamentals-researcher.md ← Step 1: 기업 개요/경쟁력
financials-analyzer.md     ← Step 2: 재무제표/밸류에이션
industry-analyzer.md       ← Step 3: 산업/시장 환경
momentum-analyzer.md       ← Step 4: 주가 모멘텀/수급
risk-assessor.md           ← Step 5: 리스크 평가
investment-advisor.md      ← Step 6: 투자 의견/추천
```

## 출력 규칙

- 리포트 파일명: `YYYY-MM-DD-종합분석리포트.md` + `.pdf` (동일 날짜 중복 시 종목명 suffix 추가)
- 저장 위치: 이 폴더 루트 (`stock-agent-analyer/result/`)
- PDF: reportlab + HYGothic-Medium / HYSMyeongJo-Medium 한글 폰트 사용

## 기본 동작 원칙

1. 단일 종목 → 6단계 전체 파이프라인 실행
2. 섹터/테마 → 주요 종목 3~5개 선별 후 각각 분석 → 비교표 포함
3. 빠른 의견 요청 → Step 1, 2, 6만 실행 (간략 리포트)
4. 모든 분석에 면책 조항 필수 포함

## 주의사항

- 본 시스템의 분석은 AI 기반 리서치 자료이며 투자 권유가 아닙니다
- 실제 투자 전 공인 재무상담사와 상의를 권고합
# 📊 Stock Analyst Agents — 시스템 아키텍처 및 사용법

## 개요

증권사 애널리스트 수준의 종목 분석을 수행하는 멀티 에이전트 시스템입니다.
Claude Code 서브에이전트(YAML frontmatter + Markdown) 형식으로 구성되어 있으며,
오케스트레이터가 5개의 전문 서브에이전트를 순차적으로 호출하여 종합 분석 리포트를 생성합니다.

## 디렉토리 구조

```
.claude/agents/
├── stock-analyst.md              # 🎯 오케스트레이터 (메인 에이전트)
├── fundamentals-researcher.md    # Step 1: 기업 개요 리서치
├── financials-analyzer.md        # Step 2: 재무 분석
├── industry-analyzer.md          # Step 3: 산업/시장 분석
├── momentum-analyzer.md          # Step 4: 모멘텀/수급 분석
├── risk-assessor.md              # Step 5: 리스크 평가
└── investment-advisor.md         # Step 6: 종합 의견 & 추천픽
```

## 분석 파이프라인

```
사용자 입력 (종목명 or 섹터)
        │
        ▼
┌─────────────────────────────┐
│   stock-analyst (오케스트레이터)  │
│   - 입력 파싱 & 분석 계획 수립     │
│   - 서브에이전트 순차 호출         │
│   - 최종 리포트 조립              │
└──────────┬──────────────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
  단일 종목    섹터/테마
     │           │
     ▼           ▼
┌────────────────────────────────────────────┐
│  Step 1: fundamentals-researcher           │
│  → 기업 개요, 사업 모델, 경쟁 우위           │
├────────────────────────────────────────────┤
│  Step 2: financials-analyzer               │
│  → 재무제표 분석, 밸류에이션, 수익성          │
├────────────────────────────────────────────┤
│  Step 3: industry-analyzer                 │
│  → 산업 트렌드, TAM/SAM, 경쟁 구도          │
├────────────────────────────────────────────┤
│  Step 4: momentum-analyzer                 │
│  → 주가 모멘텀, 수급 동향, 기술적 분석       │
├────────────────────────────────────────────┤
│  Step 5: risk-assessor                     │
│  → 리스크 요인 식별, 시나리오 분석           │
├────────────────────────────────────────────┤
│  Step 6: investment-advisor                │
│  → 투자 의견, 목표 주가, 추천픽 & 근거       │
└────────────────────────────────────────────┘
           │
           ▼
   📋 종합 분석 리포트 출력
```

## 사용법

### 1. 키움증권 REST API 준비

```bash
# 1) openapi.kiwoom.com 에서 API 사용 신청
# 2) App Key / Secret Key 발급
# 3) 본인 서버 IP 등록 (필수)
# 4) 모의투자 신청 (테스트용)
```

### 2. kiwoom-mcp 서버 설치

```bash
# kiwoom-mcp 클론 및 빌드
git clone https://github.com/kwonsw812/kiwoom-mcp.git
cd kiwoom-mcp
npm install && npm run build
```

### 3. Claude Code에 MCP 서버 등록

```bash
# CLI로 등록
claude mcp add kiwoom -- node /절대경로/kiwoom-mcp/dist/index.js \
  --env KIWOOM_APP_KEY="발급받은_APP_KEY" \
  --env KIWOOM_SECRET_KEY="발급받은_SECRET_KEY" \
  --env KIWOOM_ACCOUNT_NO="계좌번호10자리" \
  --env KIWOOM_IS_MOCK="true"
```

또는 `claude_desktop_config.json`에 직접 추가:

```json
{
  "mcpServers": {
    "kiwoom": {
      "command": "node",
      "args": ["/절대경로/kiwoom-mcp/dist/index.js"],
      "env": {
        "KIWOOM_APP_KEY": "발급받은_APP_KEY",
        "KIWOOM_SECRET_KEY": "발급받은_SECRET_KEY",
        "KIWOOM_ACCOUNT_NO": "계좌번호10자리",
        "KIWOOM_IS_MOCK": "true"
      }
    }
  }
}
```

> ⚠️ `KIWOOM_IS_MOCK="true"`로 설정하면 모의투자 서버에 접속합니다.
> 실거래 시 `"false"`로 변경하세요.

### 4. 에이전트 파일 설치

```bash
mkdir -p .claude/agents
cp stock-analyst-agents/*.md .claude/agents/
```

### 5. 연결 확인

```bash
claude mcp list          # kiwoom 서버가 목록에 있는지 확인
claude agents            # 에이전트 7개가 등록되었는지 확인
```

### 2. 호출 방법

Claude Code에서 자연어로 호출하거나 명시적으로 지정할 수 있습니다:

```
# 자연어 호출 (자동 매칭)
"삼성전자 종목 분석해줘"
"반도체 섹터 유망 종목 추천해줘"
"NVIDIA 투자할 만한지 분석해줘"

# 명시적 호출
@stock-analyst "현대자동차 종합 분석 리포트 작성해줘"
```

### 3. 출력 형식

각 분석은 다음 구조의 마크다운 리포트로 출력됩니다:

```
# [종목명] 종합 분석 리포트
- 작성일: YYYY-MM-DD

## 1. 기업 개요
## 2. 재무 분석
## 3. 산업/시장 분석
## 4. 모멘텀/수급 분석
## 5. 리스크 요인
## 6. 투자 의견 & 추천
```

## 데이터 소스

### 키움증권 REST API (MCP 서버)
모든 에이전트에 `mcpServers: [kiwoom]`이 설정되어 있어 실시간 데이터를 조회합니다:

| 데이터 | 용도 | 사용 에이전트 |
|--------|------|-------------|
| 현재가/시세 | 실시간 주가, 등락률 | 전체 |
| 일봉/주봉/월봉 | 차트 분석, 기술적 지표 | momentum-analyzer |
| 투자지표 (PER/PBR/ROE) | 밸류에이션 | financials-analyzer |
| 투자자별 매매동향 | 수급 분석 | momentum-analyzer |
| 공매도/대차잔고 | 리스크 모니터링 | risk-assessor |
| 업종별 시세 | 산업 비교 | industry-analyzer |
| 계좌 잔고 | 포트폴리오 맥락 | investment-advisor |
| 조건검색 | 종목 스크리닝 | stock-analyst |

### WebSearch (보완)
키움 API로 커버되지 않는 정성적 분석에 활용:
- 기업 뉴스, IR 자료, 사업보고서 (DART)
- 산업 트렌드, 규제 변화, ESG 이슈
- 글로벌 매크로 동향, 컨센서스 데이터
- 해외 종목 분석 시 Yahoo Finance, SEC Filing 등

## 커스터마이징

### 모델 설정
- 오케스트레이터 및 모든 서브에이전트: `opus`
- 비용 절감이 필요한 경우 서브에이전트를 `sonnet` 또는 `haiku`로 변경 가능

### MCP 서버 추가 확장
DART, Yahoo Finance 등 추가 MCP 서버를 연결하여 데이터 소스를 확장할 수 있습니다:

```yaml
mcpServers:
  - kiwoom         # 키움증권 실시간 시세/수급
  - dart-api       # DART 공시/재무제표 (별도 구축 필요)
  - yahoo-finance  # 해외 주식 데이터 (별도 구축 필요)
```

## 주의사항

⚠️ **투자 판단 보조 도구**입니다. AI가 제공하는 분석은 참고 자료이며,
실제 투자 결정은 반드시 본인의 판단과 전문가 상담을 거쳐야 합니다.
과거 실적이 미래 수익을 보장하지 않습니다.

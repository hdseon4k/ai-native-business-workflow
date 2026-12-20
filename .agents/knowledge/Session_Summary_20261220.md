# Session Summary (2026-12-20)

- **관련 허브**: [[README]]

## 주요 작업 내역
1. **WSL2 Docker Engine 구축**: WSL2 `Ubuntu` 내부에 Docker Engine(`29.10.2`) 및 Docker Compose(`v5.8.1`) 설치, `hdseon` 사용자 `docker` 그룹 추가.
2. **n8n MCP 연동**: `mcp_config.json`에 `n8n` MCP 서버(`http://localhost:5678/mcp-server/http`, Bearer 토큰 인증) 등록 및 연결 검증.
3. **실습용 워크플로우 JSON 생성 및 v3.6.8 정합성 수정**:
   - `03_workflows/week01_handson_1a_basic_llm.json` 신규 생성.
   - `week01_structured_extraction.json`, `week03_react_agent_with_subworkflows.json`, `week04_hitl_approval_and_fallback.json`, `week05_e2e_enterprise_capstone.json`의 n8n v3.6.8 호환성 결함(`outputParserStructured` `manual`/`inputSchema`, `IF` v2 `FilterValue`, `toolWorkflow` `={{ $workflow.id }}`, `vectorStoreQdrant` `v1.4`, `toolVectorStore` `model` 연결 등) 수정 및 검증.
4. **웹북(Week 01~05) 갱신 및 GitHub Pages 배포**:
   - 전 주차 Lab A/B에 JSON Import `> [!TIP]` 박스 및 Credential 상세값 추가.
   - n8n v3.6.8 UI 명칭(`Create workflow`, `Import from file...`, `Execute workflow`, `Execute step`, `Publish`, `Base URL`) 통일.
   - GitHub `main` 푸시 및 GitHub Pages 자동 배포(`success`) 확인.

#Session #Knowledge

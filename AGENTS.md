# AGENTS.md

This repository hosts a Python MCP server for the dataset `영화진흥위원회_박스오피스`.

## Product Scope

- Support Streamable HTTP MCP only.
- Do not add `stdio`, `sse`, or transport-selection features unless explicitly requested.
- Keep the public MCP surface focused on the KOFIC box-office dataset exposed by `getKFCC0502`.

## Architecture

Follow SOLID boundaries when making changes.

- `src/kofic_box_office_mcp/server.py`
  - MCP registration and process startup only.
  - Keep tool handlers thin.
  - No HTTP request building, response parsing, or environment loading here.

- `src/kofic_box_office_mcp/bootstrap.py`
  - Composition root only.
  - Build settings, response parser, gateway, and service objects.

- `src/kofic_box_office_mcp/service.py`
  - Application/use-case layer.
  - Validate user inputs, normalize pagination arguments, and delegate to the gateway.
  - Depend on abstractions such as `KoficBoxOfficeGateway`, not concrete transport details.

- `src/kofic_box_office_mcp/gateway.py`
  - External API boundary.
  - Own HTTP transport concerns only.
  - Delegate payload decoding and normalization to `response_parser.py`.

- `src/kofic_box_office_mcp/response_parser.py`
  - Decode JSON or XML responses from the KOFIC box-office API.
  - Normalize payloads into the stable MCP-facing response shape.

- `src/kofic_box_office_mcp/settings.py`
  - Environment/config loading only.

- `src/kofic_box_office_mcp/runtime.py`
  - Streamable HTTP runtime config only.

- `src/kofic_box_office_mcp/reference.py`
  - Static/reference payload construction only.

- `src/kofic_box_office_mcp/validation.py`
  - Shared validation helpers only.

- `src/kofic_box_office_mcp/constants.py`
  - Static dataset metadata and output field definitions only.

## Change Rules

- Prefer extending the service and gateway layers over adding logic to MCP tool functions.
- If new API datasets are added later, create a focused service/gateway pair or a clearly separated adapter instead of stacking conditionals into the existing implementation.
- Keep error messages user-facing and actionable.
- Avoid framework-heavy abstractions. Use small protocols, dataclasses, and explicit composition.
- Preserve the Streamable HTTP default endpoint at `http://127.0.0.1:8000/mcp` unless there is a deliberate runtime change.

## Runtime Rules

- `scripts/run_http.sh` is the supported local launch path.
- `.env.example` must reflect the actually supported runtime variables.
- A change to `AGENTS.md` does not require restarting the MCP server by itself.
- If `AGENTS.md` changes, restart the coding-agent session or client so the new instructions are picked up.

## Restart Guidance

- If runtime code, service code, environment-variable handling, or dependency wiring changes, surface the restart commands in the response.
- If only `AGENTS.md` changed, do not tell the user to restart the MCP server.
- If only `AGENTS.md` changed, tell the user to restart the coding-agent session or client instead.

## Testing

Run these after meaningful changes:

```bash
bash -n scripts/run_http.sh
python3 -m compileall src tests
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Docs

- Update `README.md` when changing runtime behavior, environment variables, or launch steps.
- Keep examples aligned with Streamable HTTP at `http://127.0.0.1:8000/mcp` unless the default changes.

## 코드리뷰 검토 및 직접 머지

- 사용자가 “코드리뷰 검토”를 요청하면 이 저장소의 열린 PR을 확인합니다. PR 생성이나 단순 상태 조회만으로는 머지하지 않습니다.
- 리뷰 본문, 일반 댓글, 인라인 댓글과 대댓글을 모두 읽고 최신 변경과 대조합니다. 실제 결함, 오탐, 후속 개선을 구분하고 판단 근거와 처리 결과를 해당 PR에 중복 없이 남깁니다.
- 수정이 필요하면 수정·검증 후 해당 브랜치에 push하고 머지하지 않습니다. 새 커밋에 대한 재리뷰를 기다립니다.
- **이슈가 없으면 사용자 확인을 기다리지 않고 직접 머지합니다.** 최신 변경에 대한 리뷰가 완료되고 차단 이슈와 충돌이 없으며 필수 승인과 필수 CI가 모두 통과한 Ready PR만 대상입니다. 검사가 생략되거나 대기 중이면 통과로 간주하지 않습니다. 필수 CI가 없다면 저장소의 검증 절차를 실행하고, 검증할 수 없으면 보류합니다.
- 머지 직전에 새 리뷰·댓글, 대상 브랜치와 최신 커밋을 다시 확인하고 검토한 head SHA를 고정해 머지합니다. 변경이 있으면 다시 검토합니다. 저장소 보호 규칙, 별도 배포 승인 조건 및 사용자의 명시적인 대기 요청을 우회하지 않습니다.
- 의존 PR은 선행 PR부터 처리합니다. 후속 PR이 닫히지 않도록 대상 브랜치와 자동 삭제 설정을 확인하고, 대상 변경 후에는 새 기준으로 리뷰와 검증을 다시 확인합니다. 안전한 순서를 보장할 수 없으면 보류합니다.
- 완료 후 PR별 머지 결과, 보류 사유, 의미 있는 후속 개선을 보고합니다.

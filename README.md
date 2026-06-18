# relational-db skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Engines](https://img.shields.io/badge/engines-MySQL%20%7C%20MariaDB%20%7C%20SQL%20Server-blue)
![Skill spec](https://img.shields.io/badge/agentskills.io-SKILL.md-success)
![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-8A2BE2)

AI 에이전트(Claude Code, Codex, Cursor 등)를 위한 **엔진 중립 관계형 데이터베이스 스킬**입니다.
특정 SQL 방언에 묶이지 않고 **MySQL · MariaDB · SQL Server(MSSQL)** 등 ANSI-SQL 계열 RDBMS에
공통으로 적용되는 설계·인덱싱·쿼리 튜닝·트랜잭션·마이그레이션 지식을 담았습니다. 구문이 갈리는
지점만 엔진별 노트로 병기합니다.

## 구조

```
skills/
└── relational-db/
    ├── SKILL.md          # 핵심 워크플로우 + 섹션 요약 (먼저 로드)
    └── references/       # 주제별 심화 문서 (필요할 때만 로드)
```

`SKILL.md`는 짧은 워크플로우와 각 영역의 핵심 규칙만 담고, 상세 내용은 `references/`의 주제별
문서로 분리되어 있습니다. 에이전트는 작업과 관련된 reference만 선택적으로 읽습니다.

## 설치 / 사용

- **Claude Code**: 이 `skills/relational-db` 디렉토리를 `~/.claude/skills/`(전역) 또는
  프로젝트의 `.claude/skills/` 아래에 복사하면 `Skill` 도구로 로드됩니다.
- **Codex**: `~/.agents/skills/` 아래에 복사합니다.
- **기타 에이전트**: `SKILL.md`의 frontmatter(`name`/`description`)를 해당 플랫폼의 스킬
  스펙([agentskills.io/specification](https://agentskills.io/specification))에 맞춰 등록합니다.

## 사용 예시

설치 후 에이전트는 DB 관련 작업이 `description`의 트리거에 맞으면 이 스킬을 자동으로 로드합니다.
스킬은 먼저 **엔진과 메이저 버전을 확인**한 뒤, 관련 `references/` 문서만 선택적으로 읽어
근거(실행 계획·지표) 기반으로 가장 작은 변경을 제안합니다.

대표 프롬프트 → 스킬이 유도하는 결과:

| 사용자 프롬프트                                                                | 스킬이 안내하는 내용 (참조 문서)                                                                                                                                                                                              |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "이 쿼리 느려요: `... WHERE YEAR(created_at)=2024 ... LIMIT 20 OFFSET 100000`" | 함수 감싼 컬럼을 범위 조건으로 SARGable 재작성 + 깊은 OFFSET → keyset 페이지네이션 ([query-optimization](skills/relational-db/references/query-optimization.md), [pagination](skills/relational-db/references/pagination.md)) |
| "5천만 행 테이블에 `NOT NULL` 기본값 컬럼 추가"                                | expand→backfill→contract, `ALGORITHM=INSTANT/INPLACE`·MSSQL `ONLINE=ON`, 청크 백필, 롤백 ([migrations-and-ddl](skills/relational-db/references/migrations-and-ddl.md))                                                        |
| "고write 테이블 PK는 auto-increment vs 랜덤 UUID?"                             | 좁고 단조 증가하는 정수 PK 권장, 필요 시 UUIDv7/ULID ([keys-and-constraints](skills/relational-db/references/keys-and-constraints.md))                                                                                        |
| "데드락이 가끔 나요"                                                           | 일관된 락 순서·짧은 트랜잭션·백오프 재시도(에러 1213/1205) ([locking-and-deadlocks](skills/relational-db/references/locking-and-deadlocks.md))                                                                                |
| "MySQL에서 짠 SQL을 SQL Server로 옮겨야 해요"                                  | auto-increment·페이지네이션·upsert·식별자 인용 등 방언 매핑 ([engine-dialect-cheatsheet](skills/relational-db/references/engine-dialect-cheatsheet.md))                                                                       |

명시적으로 호출하려면 (Claude Code):

```
> relational-db 스킬로 이 스키마 인덱스 검토해줘
```

또는 자연어로 DB 작업을 요청하면 트리거에 맞을 때 자동 로드됩니다.

## 다루는 범위 / 다루지 않는 것

**다룸** — 엔진 공통의 판단이 필요한 영역: 정규화, 키/제약, 데이터 타입 선택, 인덱싱,
쿼리 최적화, 실행 계획 분석, 트랜잭션/격리수준, 락/데드락, 페이지네이션, 무중단 마이그레이션.

**다루지 않음** — 특정 엔진 전용 기능(InnoDB 내부, MVCC/VACUUM, T-SQL 전용 구문, 복제/샤딩
토폴로지), 그리고 정규식으로 강제 가능한 단순 린트 규칙. 엔진 고유 심화는 해당 엔진의 공식
문서나 전용 스킬을 사용하세요.

## 출처 (Attribution)

다음 3개 저장소를 분석하여 엔진 공통 지식만 추려 재구성했습니다. 세 저장소 모두 **MIT License**로
배포되며, 각 원저작권 고지는 [`LICENSE`](LICENSE)의 Third-Party Notices에 포함되어 있습니다.

| 저장소 (저작권자)                                                                                                                | 라이선스 | 기여                                                           |
| -------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------------------------- |
| [database-skills](https://github.com/planetscale/database-skills) (PlanetScale, 2026)                                            | MIT      | SKILL.md 형식 표준 및 인덱싱·트랜잭션·락·쿼리 최적화 모범 사례 |
| [Database-Design-…ERD…](https://github.com/Abdelwahab-Shandy/ER-Diagrams-And-Relational-Schemas) (Abdelwahab Ahmed Shandy, 2024) | MIT      | 설계 기초: ERD/EERD, 정규화, 키/제약, DDL/DML                  |
| [Database_design_and_management](https://github.com/CCFGomes/Database_design_and_management) (Carla Gomes, 2023)                 | MIT      | 운영 패턴: 테이블/시퀀스, 인덱스, 마이그레이션                 |

## 라이선스

이 프로젝트는 [MIT License](LICENSE)로 배포됩니다. 위 세 저장소가 모두 MIT로 배포되므로
파생물인 이 스킬도 MIT로 호환되며, MIT가 요구하는 원저작권·허가 고지는 `LICENSE` 파일의
Third-Party Notices 절에 함께 수록했습니다.

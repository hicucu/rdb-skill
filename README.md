# relational-db skill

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

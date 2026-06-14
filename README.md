# design-process-kit

제품급 서비스를 **코드 작성 전에 단단히 설계**하기 위한 진행 프레임워크.
신규 프로젝트에 그대로 복사해서 쓰는 **시드(seed)** 형태로 제공한다.

두 개의 축으로 구성된다:

- **진행 방법론** — 기획 → 아키텍처 → 데이터모델 반복검토 → 정합성 검증 → 기능정의 ([`method/01-process.md`](method/01-process.md))
- **의사결정 기록** — RFC(논의) → ADR(확정)으로 결정을 박제 ([`method/02-decision-records.md`](method/02-decision-records.md))

핵심 철학: **합의 → 박제 → 반복검증.** 추측으로 진행하지 않고, 굵직한 결정은 불변으로 박제하며,
데이터모델은 검토 축을 바꿔가며 여러 번 다듬는다.

## 빠른 시작

이 레포 내용을 신규 프로젝트 루트에 복사한다:

```bash
# 예: 새 프로젝트에 시드 적용
git clone https://github.com/<you>/design-process-kit.git
cp -r design-process-kit/{CLAUDE.md,decisions} my-project/
# 방법론 전문이 필요하면 method/도 함께 복사 (안 쓰면 생략)
cp -r design-process-kit/method my-project/
```

복사 후:

1. `CLAUDE.md`가 AI 에이전트(및 사람)의 진행 규칙이 된다. 그대로 두면 방법론대로 진행된다.
2. 결정이 생기면 `decisions/`에 RFC/ADR로 기록한다.
3. 설계 산출물(`docs/`)은 **미리 만들지 않는다.** 진행 단계에 도달했을 때 생성한다.

## 구조

```
design-process-kit/
├── CLAUDE.md                 # ★ AI 진행 가이드 (복사 대상)
├── decisions/                # 의사결정 기록 시드 (복사 대상)
│   ├── README.md             #   인덱스 + 프로세스 요약
│   ├── ADR/                  #   내려진 결정 (확정 후 불변)
│   │   ├── README.md         #     목록 표
│   │   └── TEMPLATE.md
│   └── RFC/                  #   결정에 이르는 토론
│       ├── README.md         #     목록 표 + 상태 정의
│       └── TEMPLATE.md
├── method/                   # 방법론 전문 (읽기용, 복붙 후 삭제 가능)
│   ├── 01-process.md         #   진행 방법론
│   └── 02-decision-records.md#   RFC → ADR 패턴
├── README.md                 # 이 파일 (복붙 후 프로젝트 README로 교체)
└── LICENSE                   # CC BY 4.0
```

설계 산출물 폴더(`docs/00-planning/`, `docs/01-architecture/`, `docs/02-features/`)는
**시드에 포함하지 않는다.** 진행하면서 필요할 때 생성한다(자세한 규칙은 `CLAUDE.md` 참조).

## 어떤 프로젝트에 쓰나

- 되돌리기 비싼 결정이 여럿이고, 데이터모델·아키텍처를 먼저 굳혀야 하는 제품급 서비스
- 코드보다 합의·기록이 앞서야 하는 협업 프로젝트
- AI 에이전트와 함께 설계를 진행하며 "왜 그렇게 결정했나"를 추적하고 싶은 경우

일상 버그수정·소규모 스크립트에는 과하다. 의사결정 기록(`decisions/`)만 떼어 쓸 수도 있다.

## 라이선스

[CC BY 4.0](LICENSE) — 자유롭게 쓰고 고치되 출처를 밝힌다.

## 출처

- 의사결정 기록 패턴: Michael Nygard, "Documenting Architecture Decisions" (2011) / IETF RFC 프로세스

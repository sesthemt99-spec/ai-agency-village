# UE5 클래스·Blueprint 구조 설계 (v0.2.0 챕터 1)

- 작성: 총괄 클로드 | 작성일: 2026-12-26 | 상태: 초안 v0.1
- 근거: `docs/plan/project_brief.md`, `docs/research/mob_puzzle_draft.md`
- 이후 반영 예정: 제미나이 `bestiary.md`·`puzzle_gimmicks.md`, 코덱스 `hud_spec.md`

---

## 1. 환경

| 항목 | 값 |
|---|---|
| 엔진 버전 | 미설치 (2026-12-26 확인). 에픽게임즈 런처의 최신 안정 5.x 설치 예정, 설치 후 여기에 기입 |
| UE5 프로젝트 경로 | `E:\UE5_Projects\HorrorShooter` |
| 프로젝트 템플릿 | First Person 템플릿, C++ 프로젝트로 생성 (BP만 써도 되고, 나중에 C++ 추가가 쉬움) |
| 개발 방식 | Blueprint 우선, 공통·수치 로직만 C++ |
| 버전 관리 | 이 문서 저장소와 분리. 로컬 git만 사용, LFS 준비 전까지 원격 푸시 보류 |
| C++ 클래스 접두어 | `HS` (HorrorShooter) 예: `AHSWeaponBase` |

---

## 2. 전체 구조

```text
GameMode (BP_HSGameMode)
├── PlayerController (BP_HSPlayerController)
│   ├── Enhanced Input (IMC_Default)
│   └── HUD 생성 (WBP_HUD)
├── Player (BP_HSPlayer ← AHSCharacter)
│   ├── HSHealthComponent        체력, 피해 처리, 사망
│   ├── HSWeaponInventoryComponent  무기 3슬롯, 교체, 탄약
│   └── HSInteractionComponent   E키 조사·조작
├── Weapons (BP_Weapon_* ← AHSWeaponBase)
│   └── 수치는 DA_Weapon_* 데이터 에셋
├── Enemies (BP_Enemy_* ← AHSEnemyBase)
│   ├── HSHealthComponent (공용)
│   ├── AI: BP_HSAIController + BT_Enemy_Basic
│   └── 수치는 DT_EnemyStats 데이터 테이블
└── Puzzles (BP_Puzzle_* + 부품 액터)
    └── BPI_Shootable / BPI_Interactable 인터페이스로 연결
```

---

## 3. C++ / Blueprint 분담

| 영역 | C++ | Blueprint |
|---|---|---|
| 체력·피해 | `UHSHealthComponent` (피해 배율 계산, 이벤트) | 피격 연출, 사망 연출 |
| 무기 | `AHSWeaponBase` (사격 트레이스, 탄약, 연사 제한) | 무기별 메시·사운드·이펙트, 반동 연출 |
| 피해 타입 | `UHSDamageType_Physical`, `UHSDamageType_Phase` | 없음 |
| 인벤토리 | `UHSWeaponInventoryComponent` (슬롯, 교체, 탄약 보충) | 교체 애니메이션 |
| 적 | `AHSEnemyBase` (스탯 적용, 경직) | 몹별 외형, 머티리얼, BT 세부 |
| AI | 없음 (BT·Blackboard로 처리) | `BT_Enemy_Basic`, BT 태스크 |
| 퍼즐 | 없음 | 퍼즐 전부 (순서·타이머·힌트) |
| HUD | 없음 | UMG 위젯 전부 |

C++이 부담되면 위 C++ 항목도 같은 이름의 Blueprint로 먼저 만들고, 나중에 옮겨도 구조는 같습니다.

---

## 4. 플레이어

### 4-1. 입력 (Enhanced Input, `IMC_Default`)

| Input Action | 키 | 동작 |
|---|---|---|
| `IA_Move` | W A S D | 이동 |
| `IA_Look` | 마우스 | 시점 |
| `IA_Fire` | 마우스 왼쪽 | 사격 |
| `IA_Reload` | R | 재장전 |
| `IA_Interact` | E | 조사·조작 |
| `IA_Weapon1` / `2` / `3` | 1 / 2 / 3 | 무기 슬롯 선택 |
| `IA_WeaponScroll` | 마우스 휠 | 다음/이전 무기 |
| `IA_Flashlight` (제안) | F | 손전등 켜기/끄기 (공포 연출용, 브리프 외 추가 제안) |

### 4-2. 컴포넌트

| 컴포넌트 | 주요 값 | 이벤트 (HUD·퍼즐이 받음) |
|---|---|---|
| `HSHealthComponent` | MaxHealth 100, CurrentHealth | `OnHealthChanged(Current, Max)`, `OnDeath()` |
| `HSWeaponInventoryComponent` | Slots[3], CurrentSlot, 탄약(무기별) | `OnWeaponChanged(SlotIndex, WeaponData)`, `OnAmmoChanged(InMag, Reserve)`, `OnWeaponAcquired(SlotIndex)` |
| `HSInteractionComponent` | 조사 거리 200cm, 카메라 정면 트레이스 | `OnInteractTargetChanged(Prompt)`, `OnHintRequested(Text, Duration)` |

---

## 5. 무기

### 5-1. 클래스

| 클래스 | 부모 | 데이터 에셋 | 슬롯 |
|---|---|---|---|
| `BP_Weapon_Pistol` | `AHSWeaponBase` | `DA_Weapon_Pistol` | 1 |
| `BP_Weapon_Shotgun` | `AHSWeaponBase` | `DA_Weapon_Shotgun` | 2 |
| `BP_Weapon_PhaseGun` | `AHSWeaponBase` | `DA_Weapon_PhaseGun` | 3 |

### 5-2. 데이터 에셋 항목 (`UHSWeaponData`, 제미나이 초안 수치)

| 항목 | 권총 | 샷건 | 특수총 (위상 분해기) |
|---|---|---|---|
| DamagePerHit | 20 | 10 × 7발 | 25 |
| HeadshotMultiplier | 1.5 | 1.0 | 1.0 |
| PelletCount | 1 | 7 | 1 |
| SpreadDegrees | 0.5 | 6 | 0.5 |
| FireRate (발/초) | 3.0 | 0.9 | 1.5 |
| MagSize | 12 | 6 | 8 |
| MaxReserve | 48 | 18 | 24 |
| DamageType | Physical | Physical | Phase |
| Range (cm) | 5000 | 1500 | 3000 |
| NoiseLoudness (AI 청각) | 1.0 | 1.5 | 0.5 |

### 5-3. 사격 흐름

1. `IA_Fire` → 인벤토리가 현재 무기의 `TryFire()` 호출
2. 연사 간격·탄약 확인 → 탄약 1 소비, `OnAmmoChanged` 발송
3. 카메라 기준 라인 트레이스 (`PelletCount`만큼, 퍼짐 적용), 채널 `WeaponTrace`
4. 맞은 대상에 `ApplyPointDamage(DamageType 포함)`
5. 맞은 대상이 `BPI_Shootable`이면 `OnShot(DamageType, Hit)`도 호출 (퍼즐용)
6. `MakeNoise`로 AI 청각에 알림

---

## 6. 피해 타입과 유령 처리

| 대상 | Physical 배율 | Phase 배율 | 특수 반응 |
|---|---|---|---|
| 배회자 (실체형) | 1.0 | 0.15 | 특수탄은 약한 경직만 |
| 돌진체 (실체형) | 1.0 | 0.15 | 샷건 넉백 |
| 잔영체 (유령형) | 0.0 | 1.0 | 특수탄 피격 시 0.4초 경직 |
| 위상 공명 노드 (퍼즐) | 0.0 | 1.0 | 일반탄 피격 시 힌트 1회 |

- 배율은 `HSHealthComponent`가 DamageType을 보고 적용합니다.
- 일반탄도 유령에 **맞기는 하고** 피해만 0입니다. 그래야 "통하지 않는다"는 연출(무효음, 파동 이펙트)을 보여 줄 수 있습니다.
- 유령 외형: 반투명 머티리얼 `M_Ghost_Base` (Translucent, Fresnel 테두리, Opacity 0.35~0.5), 피격 시 Opacity를 잠깐 올리는 파라미터 `HitFlash`.

---

## 7. 적

### 7-1. 클래스

| 클래스 | 계열 | v0.2.0 | 데이터 행 (`DT_EnemyStats`) |
|---|---|---|---|
| `BP_Enemy_HollowWalker` (배회자) | 실체형 | 필수 | HP 60, 속도 220, 공격 20 / 1.5초 |
| `BP_Enemy_WispShade` (잔영체) | 유령형 | 필수 | HP 50, 속도 300 (부유), 공격 20 / 1.6초 |
| `BP_Enemy_SkitterStalker` (돌진체) | 실체형 | 권장 | HP 40, 속도 480, 공격 15 / 1.1초 |

모두 `AHSEnemyBase`를 부모로 합니다. 속도 단위는 cm/s입니다 (제미나이 초안 m/s × 100).

### 7-2. AI

- 컨트롤러: `BP_HSAIController` + AI Perception (시각 + 청각)
- Behavior Tree: `BT_Enemy_Basic`, Blackboard `BB_Enemy`

| Blackboard 키 | 타입 | 용도 |
|---|---|---|
| `TargetActor` | Object | 발견한 플레이어 |
| `LastKnownLocation` | Vector | 마지막으로 본·들은 위치 |
| `State` | Enum `E_EnemyState` | Idle, Patrol, Alert, Chase, Attack, Stagger, Dead |

상태 흐름: `Patrol → (소리) Alert → (발견) Chase → (사거리 안) Attack → (놓침) Alert → Patrol`. `Stagger`는 어느 상태에서든 끼어들고 끝나면 이전 상태로 돌아갑니다.

---

## 8. 퍼즐

### 8-1. 공통 인터페이스

| 인터페이스 | 함수 | 쓰는 곳 |
|---|---|---|
| `BPI_Shootable` | `OnShot(DamageType, HitResult)` | 잠금 핀, 위상 노드 |
| `BPI_Interactable` | `Interact(Instigator)`, `GetPrompt() → Text` | 스위치, 제어반, 충전 콘솔, 픽업 |

### 8-2. 부품 액터

| 액터 | 인터페이스 | 역할 |
|---|---|---|
| `BP_Door` | 없음 | `Open()`, `Close()`, 잠금 여부 |
| `BP_LockPin` | Shootable | Physical 피격 시 파괴 → 연결된 문 열기 |
| `BP_SequenceSwitch` | Interactable | 순서 번호를 가진 스위치, 퍼즐에 알림 |
| `BP_ControlPanel` | Interactable | 조사 시 안내 문구, 상태등 표시 |
| `BP_PhaseNode` | Shootable | Phase 피격 시 안정화, 일반탄이면 힌트 |
| `BP_ChargeConsole` | Interactable | 특수총 탄약이 4 미만이면 4로 보충 |
| `BP_AmmoPickup` | Interactable | 무기별 탄약 지급 (소프트락 방지용 고정 배치 포함) |

### 8-3. 퍼즐 1: `BP_Puzzle_SecurityShutter` (보안 셔터 비상 해제)

| 단계 | 조건 | 결과 |
|---|---|---|
| 1 | 제어반 조사 | 안내 "A(창고) → B(접수실) 순서로 복구" |
| 2 | 잠금 핀에 Physical 피격 | 창고 문 열림 |
| 3 | 스위치 A 조작 | 상태등 1 점등 |
| 4 | 스위치 B 조작 (A 이후) | 상태등 2 점등, 셔터 열림 |
| 실패 | A 전에 B 조작 | 스파크·경고음, B 원위치, 안내 표시 |
| 힌트 | 제어반 조사 후 30초 동안 핀 미파괴 | 핀 주변 비상등 깜빡임 |
| 소프트락 방지 | 항상 | 창고 앞 권총 탄약 3발 고정 배치 |

### 8-4. 퍼즐 2: `BP_Puzzle_PhaseSeal` (위상 봉인 문 해제)

| 단계 | 조건 | 결과 |
|---|---|---|
| 1 | 노드 1개 Phase 피격 | 노드 안정화, 12초 타이머 시작, 램프 점등 |
| 2 | 첫 노드 안정화 (최초 1회) | 잔영체 1기 소환 |
| 3 | 12초 안에 나머지 노드 2개 안정화 | 결계 해제, 출구 문 열림, 챕터 1 클리어 |
| 실패 | 12초 초과 | 노드 전부 초기화, 바로 재시도 (잔영체 재소환 없음) |
| 힌트 | 노드에 일반탄 피격 | "특수총 필요" 1회 표시 |
| 소프트락 방지 | 항상 | 충전 콘솔에서 4셀까지 보충 |

---

## 9. HUD (UMG)

세부 규격(위치·컬러·애니메이션)은 `docs/design/hud_spec.md`를 따릅니다.

| 위젯 | 받는 이벤트 | 표시 |
|---|---|---|
| `WBP_HUD` | 모든 하위 위젯을 묶음 | 없음 |
| `WBP_HealthBar` | `OnHealthChanged` | 체력 바, 30% 이하 경고 |
| `WBP_AmmoCounter` | `OnAmmoChanged` | 현재 탄 / 예비 탄, 부족 경고 |
| `WBP_WeaponSlots` + `WBP_WeaponSlot` ×3 | `OnWeaponChanged`, `OnWeaponAcquired` | 슬롯 3칸, 선택 강조 |
| `WBP_Crosshair` | `OnWeaponChanged` | 무기별 조준점 |
| `WBP_InteractPrompt` | `OnInteractTargetChanged` | "E 조사" 같은 안내 |
| `WBP_HintText` | `OnHintRequested` | 화면 하단 힌트 문구 |

원칙: 위젯이 매 프레임 값을 읽는 바인딩은 쓰지 않고, 컴포넌트 이벤트를 받아 갱신합니다.

---

## 10. 콘텐츠 폴더와 이름 규칙

```text
Content\HS\
├── Core\        GameMode, PlayerController, 인터페이스(BPI_*), Enum(E_*)
├── Player\      BP_HSPlayer, 입력(IA_*, IMC_*)
├── Weapons\     BP_Weapon_*, DA_Weapon_*
├── Enemies\     BP_Enemy_*, BP_HSAIController, BT_*, BB_*
├── Puzzles\     BP_Puzzle_*, BP_Door, BP_LockPin 등 부품
├── UI\          WBP_*
├── Data\        DT_EnemyStats
├── Materials\   M_*, MI_*
├── Audio\       사운드 큐
└── Maps\        L_Ch1_Observatory
```

| 접두어 | 종류 |
|---|---|
| `BP_` | Blueprint 액터·클래스 |
| `WBP_` | UMG 위젯 |
| `BPI_` | Blueprint 인터페이스 |
| `DA_` / `DT_` | 데이터 에셋 / 데이터 테이블 |
| `BT_` / `BB_` | Behavior Tree / Blackboard |
| `IA_` / `IMC_` | 입력 액션 / 입력 매핑 |
| `E_` / `S_` | Enum / Struct |
| `M_` / `MI_` / `T_` / `SM_` / `SK_` | 머티리얼 / 인스턴스 / 텍스처 / 스태틱 메시 / 스켈레탈 메시 |
| `L_` | 레벨 |

---

## 11. 구현 순서 (마일스톤)

| 단계 | 내용 | 완료 조건 |
|---|---|---|
| M0 | UE5 설치, `HorrorShooter` 프로젝트 생성, 로컬 git·.gitignore | 에디터에서 빈 맵 실행 |
| M1 | 플레이어 이동·시점·체력, 권총 사격 | 과녁에 맞으면 피해 로그 |
| M2 | 무기 3종 + 교체 + 탄약 + 피해 타입 | 1/2/3·휠 교체, 탄약 분리 동작 |
| M3 | 배회자·잔영체 + AI (돌진체는 여유 시) | 일반탄/특수탄 반응이 표대로 다름 |
| M4 | 퍼즐 1·2 + 문·픽업·충전 콘솔 | 두 퍼즐을 처음부터 끝까지 풀 수 있음, 실패·힌트 동작 |
| M5 | HUD (코덱스 시안 반영) | 체력·탄약·슬롯이 이벤트로 갱신 |
| M6 | 챕터 1 맵 블록아웃 + 배치 + 통합 테스트 | 약 15분 플레이 완주, 소프트락 없음 |
| 릴리즈 | v0.2.0 | 이 저장소에 `v0.2.0` 태그, 설계 문서 최종화 |

---

## 12. UE5 프로젝트 git 메모

UE5 프로젝트(`E:\UE5_Projects\HorrorShooter`)는 이 저장소와 따로 관리합니다.

- `.gitignore` 제외 대상: `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `.vs/`, `*.sln`
- `.gitattributes` (LFS 준비용): `*.uasset`, `*.umap`, `*.fbx`, `*.wav`, `*.png` → `filter=lfs`
- 원격 푸시는 LFS 준비 후, 챕터 1 안정화 뒤 별도 저장소로 검토

---

## 13. 열린 질문

| 질문 | 기본값 (답이 없으면) |
|---|---|
| 손전등(F) 넣을지 | 넣음, 배터리 제한 없이 |
| 사망 시 처리 | 마지막 퍼즐 시작 지점에서 재시작 (세이브 없이 체크포인트만) |
| 재장전 방식 | 탄창 단위 (샷건도 v0.2.0에서는 탄창 단위로 단순화) |
| 헤드샷 | 권총만 1.5배, 나머지 미적용 |

---

## 14. 팀 산출물과 맞춘 점 (취합 메모)

| 항목 | 제미나이 표기 | 이 설계의 표준 | 이유 |
|---|---|---|---|
| 피해 타입 이름 | `DT_PhysicalBullet`, `DT_PhaseEnergy` | `UHSDamageType_Physical`, `UHSDamageType_Phase` | `DT_`는 데이터 테이블 접두어와 겹침 |
| 위상 비명체 실체화 | 특수탄 피격 시 3초 실체화, 일반탄 50% | `HSHealthComponent`에 임시 배율 덮어쓰기 기능으로 지원 (챕터 2) | 챕터 2 확장 대비 |
| 일반탄 무효 연출 | `OnImmuneHit` 이벤트 | 같은 이름으로 `HSHealthComponent`에 추가 (배율 0일 때 발송) | 그대로 채택 |
| 플레이어 이동 속도 | 걷기 350, 달리기 550 cm/s | 채택 (달리기 키 Shift 추가는 M1에서 결정) | 몹 속도와 균형 |
| 특수총 클래스 이름 | `BP_Weapon_PhaseEmitter` | `BP_Weapon_PhaseGun` (`DA_Weapon_PhaseGun`과 짝) | 데이터 에셋 이름과 통일 |
| 퍼즐 부모 클래스 | `BP_PuzzleManager_Base` | 채택: `BP_Puzzle_SecurityShutter`, `BP_Puzzle_PhaseSeal`의 부모로 사용 (공통: 시작·완료·초기화·힌트 타이머) | 챕터 2·3 퍼즐 재사용 |

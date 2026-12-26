# HUD·무기 슬롯 UI 규격 (UMG, v0.2.0)

- 작성: 총괄 클로드 (코덱스 무응답으로 대행 초안) | 작성일: 2026-12-26 | 상태: 텍스트 규격 초안 v0.1
- 근거: `docs/architecture/ue5_architecture.md` 9번, `docs/research/bestiary.md` 무기표
- 보류: 아이콘·시안 이미지 제작 (코덱스 복귀 후 진행, 그 전에는 텍스트 자리표시자 사용)

---

## 1. 기본 원칙

1. 화면을 최대한 가린다. 공포 분위기를 위해 HUD는 작고 어둡게, 필요할 때만 강하게 보인다.
2. 위젯은 매 프레임 읽는 바인딩을 쓰지 않고, 컴포넌트 이벤트로만 갱신한다.
3. 기준 해상도는 1920×1080이다. 다른 해상도는 DPI 스케일로 맞춘다.
4. 특수총(유령 대응)은 청록색 하나로 통일해, 색만 보고도 "유령용"임을 알게 한다.

---

## 2. 컬러 (어두운 배경 `#0B0D10` 기준 대비)

| 이름 | HEX | 용도 | 대비 |
|---|---|---|---|
| `HUD_Text` | `#E6E1D6` | 숫자·기본 글자 (뼈색, 순백보다 덜 튐) | 14.9 : 1 |
| `HUD_SubText` | `#9AA3AD` | 예비 탄약, 키 번호, 보조 글자 | 7.6 : 1 |
| `HUD_Danger` | `#D2323C` | 체력 바, 체력 위험, 탄약 0 | 4.0 : 1 (굵은 글자·바에만 사용) |
| `HUD_Warning` | `#E8A33D` | 탄약 부족 경고 | 9.0 : 1 |
| `HUD_Phase` | `#4FD1C5` | 특수총 슬롯·조준점·특수총 탄약 | 10.4 : 1 |
| `HUD_Disabled` | `#5B636B` | 아직 얻지 못한 슬롯 | 3.2 : 1 (장식용) |
| `HUD_PanelBG` | `#0B0D10`, 불투명도 55% | 숫자 뒤 받침 패널 | 없음 |

- 브랜드 컬러(README 3번)는 게임 HUD에 쓰지 않는다. 게임 밖 로고·배너 전용이다.
- 빨강은 대비가 4.0이라 가는 글자에 쓰지 않는다. 바 채움색이나 굵은 큰 숫자에만 쓴다.

---

## 3. 폰트

| 용도 | 크기 (1080 기준) | 굵기 |
|---|---|---|
| 현재 탄약 숫자 | 48px | Bold |
| 예비 탄약 숫자 | 24px | Regular |
| 체력 숫자 | 24px | Bold |
| 슬롯 키 번호 | 18px | Bold |
| 조사 안내 (`E 조사`) | 22px | Regular |
| 힌트 문구 | 26px | Regular |

- **한글 폰트 필수**: UE 기본 폰트(Roboto)에는 한글이 없다. `Noto Sans KR`(무료, OFL 라이선스)을 Font 에셋 `F_HUD_Main`으로 가져와 모든 위젯에 쓴다.
- 숫자는 폭이 같은 글자(tabular figures)로 표시해, 탄약이 줄 때 숫자가 흔들리지 않게 한다.
- 가장 작은 글자(18px)도 720p에서 약 12px이 되므로 더 줄이지 않는다.

---

## 4. 레이아웃 (1920×1080)

```text
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│                                                              │
│                                                              │
│                              +          ← WBP_Crosshair      │
│                          [E] 조사       ← WBP_InteractPrompt │
│                                                              │
│                                                              │
│              특수총이 필요하다           ← WBP_HintText       │
│                                                 12 / 48      │
│  ♥ 85  ███████████░░░░                     [1] [2] [3]       │
└──────────────────────────────────────────────────────────────┘
   ↑ WBP_HealthBar (왼쪽 아래)          WBP_AmmoCounter ↑ (오른쪽 아래)
                                        WBP_WeaponSlots ↑
```

| 위젯 | Anchor | Alignment | 위치 (Offset) | 크기 (px) |
|---|---|---|---|---|
| `WBP_HealthBar` | 왼쪽 아래 (0, 1) | (0, 1) | X 48, Y -48 | 360 × 40 |
| `WBP_WeaponSlots` | 오른쪽 아래 (1, 1) | (1, 1) | X -48, Y -48 | 312 × 96 (슬롯 96 × 3 + 간격 12 × 2) |
| `WBP_AmmoCounter` | 오른쪽 아래 (1, 1) | (1, 1) | X -48, Y -156 | 312 × 64 |
| `WBP_Crosshair` | 가운데 (0.5, 0.5) | (0.5, 0.5) | X 0, Y 0 | 48 × 48 |
| `WBP_InteractPrompt` | 가운데 (0.5, 0.5) | (0.5, 0) | X 0, Y 80 | 400 × 40 |
| `WBP_HintText` | 아래 가운데 (0.5, 1) | (0.5, 1) | X 0, Y -170 | 900 × 48 |

- 화면 가장자리 여백은 모두 48px로 통일한다 (TV·와이드 모니터에서도 잘리지 않게).
- `WBP_AmmoCounter`는 슬롯 바로 위에 붙인다 (Y -48 - 96 - 12 = -156).

---

## 5. 해상도 대응 (DPI)

| 설정 | 값 |
|---|---|
| Project Settings > User Interface > DPI Scale Rule | Shortest Side |
| DPI Curve | 720 → 0.667, 1080 → 1.0, 1440 → 1.333, 2160 → 2.0 |
| 모든 위젯 | Anchor 기준 배치, 절대 좌표 금지 |

1280×720에서는 전부 0.667배가 되어 배치가 그대로 유지된다. 이 경우 여백 32px, 현재 탄약 숫자 32px이다.

---

## 6. 위젯 계층

```text
WBP_HUD (Canvas Panel)
├── WBP_HealthBar
│   ├── Icon_Heart (Image, 24×24)
│   ├── Text_HealthValue (Text)
│   └── Bar_Health (Progress Bar, 280×12)
├── WBP_AmmoCounter
│   ├── Text_InMag (Text, 48px)
│   ├── Text_Divider "/" (Text)
│   └── Text_Reserve (Text, 24px)
├── WBP_WeaponSlots (Horizontal Box)
│   └── WBP_WeaponSlot ×3
│       ├── Border_Slot (테두리 2px)
│       ├── Text_KeyNumber (왼쪽 위 "1", "2", "3")
│       ├── Image_WeaponIcon (64×64, 아이콘 전까지 Text_WeaponName으로 대체)
│       └── Text_SlotReserve (오른쪽 아래, 예비 탄약 작게)
├── WBP_Crosshair
├── WBP_InteractPrompt
│   ├── Border_Key "E"
│   └── Text_Prompt
└── WBP_HintText
    └── Text_Hint
```

---

## 7. 이벤트 연결 (설계 문서 9번과 동일)

| 위젯 | 받는 이벤트 | 하는 일 |
|---|---|---|
| `WBP_HealthBar` | `OnHealthChanged(Current, Max)` | 숫자·바 갱신, 30% 이하면 위험 연출 시작 |
| `WBP_AmmoCounter` | `OnAmmoChanged(InMag, Reserve)` | 숫자 갱신, 부족·0 경고 |
| `WBP_AmmoCounter` | `OnWeaponChanged(SlotIndex, WeaponData)` | 특수총이면 숫자 색을 `HUD_Phase`로 |
| `WBP_WeaponSlots` | `OnWeaponChanged(SlotIndex, WeaponData)` | 선택 슬롯 강조 |
| `WBP_WeaponSlots` | `OnWeaponAcquired(SlotIndex)` (추가 제안) | 비활성 슬롯을 활성으로 |
| `WBP_Crosshair` | `OnWeaponChanged` | 무기별 조준점 모양 |
| `WBP_Crosshair` | `OnImmuneHit` | 일반탄이 유령에 맞았을 때 X 표시 |
| `WBP_InteractPrompt` | `OnInteractTargetChanged(Prompt)` | Prompt가 비면 숨김 |
| `WBP_HintText` | `OnHintRequested(Text, Duration)` | 문구 표시 후 자동 사라짐 |

`OnWeaponAcquired`는 설계 문서에 없던 이벤트다. 샷건·특수총을 챕터 1 중간에 얻기 때문에 필요하다. 설계 문서에 추가 예정.

---

## 8. 상태별 표현

### 8-1. 무기 슬롯

| 상태 | 테두리 | 아이콘·글자 | 크기 |
|---|---|---|---|
| 선택됨 (권총·샷건) | `HUD_Text` 2px | 불투명도 100% | 1.1배 |
| 선택됨 (특수총) | `HUD_Phase` 2px + 바깥 빛 | `HUD_Phase` | 1.1배 |
| 선택 안 됨 | 없음 | 불투명도 50% | 1.0배 |
| 특수총 (선택 안 됨) | `HUD_Phase` 1px | `HUD_Phase` 50% | 1.0배 |
| 아직 못 얻음 | 없음 | `HUD_Disabled` 30%, 이름 대신 "—" | 1.0배 |
| 예비 탄약 0 | 그대로 | 예비 숫자 `HUD_Danger` | 그대로 |

특수총 슬롯은 선택하지 않았을 때도 청록 테두리가 있어서, 유령을 만나면 3번을 눌러야 한다는 걸 바로 알 수 있다.

### 8-2. 탄약 경고 (탄창 25% 이하)

| 무기 | 장탄 | 부족 기준 | 표현 |
|---|---|---|---|
| 권총 | 12 | 3발 이하 | 현재 탄 숫자 `HUD_Warning` + 천천히 깜빡임 |
| 샷건 | 6 | 1발 이하 | 같음 |
| 특수총 | 8 | 2셀 이하 | 같음 (기본색이 청록이므로 주황으로 바뀌는 것 자체가 경고) |
| 공통 | 탄창 0, 예비 있음 | 0 | 숫자 `HUD_Danger`, 힌트 "R 재장전" |
| 공통 | 탄창 0, 예비 0 | 0 | 숫자 `HUD_Danger`, 힌트 "탄약 없음" |

### 8-3. 체력

| 체력 | 표현 |
|---|---|
| 31% 이상 | 바 `HUD_Danger` 불투명도 70%, 숫자 `HUD_Text` |
| 30% 이하 | 바·숫자 깜빡임, 화면 가장자리 붉은 비네트 (HUD가 아닌 Post Process로, 설계 담당 클로드) |
| 피격 순간 | 바가 0.2초 흰색으로 번쩍 |

### 8-4. 조준점

| 무기 | 모양 | 색 |
|---|---|---|
| 권총 | 가운데 점 + 짧은 선 4개 | `HUD_Text` 80% |
| 샷건 | 지름 40px 원 + 가운데 점 | `HUD_Text` 80% |
| 특수총 | 지름 28px 원 + 가운데 점 | `HUD_Phase` |
| 일반탄이 유령에 맞음 | 0.3초 동안 X 모양 | `HUD_SubText` |

---

## 9. UMG 애니메이션

| 애니메이션 | 위젯 | 길이 | 내용 |
|---|---|---|---|
| `Anim_SlotSelect` | `WBP_WeaponSlot` | 0.15초 | 크기 1.0 → 1.1, 테두리 나타남 |
| `Anim_SlotAcquire` | `WBP_WeaponSlot` | 0.6초 | 비활성 → 활성, 한 번 밝게 번쩍 |
| `Anim_LowAmmoPulse` | `WBP_AmmoCounter` | 0.8초 반복 | 불투명도 100% ↔ 50% |
| `Anim_LowHealthPulse` | `WBP_HealthBar` | 1.0초 반복 | 불투명도 100% ↔ 40% |
| `Anim_DamageFlash` | `WBP_HealthBar` | 0.2초 | 바 흰색 → 원래 색 |
| `Anim_ImmuneHit` | `WBP_Crosshair` | 0.3초 | X 표시 후 사라짐 |
| `Anim_HintFade` | `WBP_HintText` | 들어옴 0.25초 / 나감 0.4초 | 표시 시간은 `Duration` 값 |
| `Anim_PromptFade` | `WBP_InteractPrompt` | 0.15초 | 나타남·사라짐 |

---

## 10. 아이콘 (코덱스 복귀 후 제작, 보류)

| 아이콘 | 원본 파일명 (README 4번 규칙) | UE 텍스처 이름 | 묘사 |
|---|---|---|---|
| 권총 | `av-icon-pistol-64.png`, `-128.png` + `.svg` | `T_UI_Icon_Pistol` | 옆모습 실루엣, 단색 흰색, 투명 배경 |
| 샷건 | `av-icon-shotgun-64.png`, `-128.png` + `.svg` | `T_UI_Icon_Shotgun` | 펌프액션 옆모습, 긴 총신 |
| 특수총 | `av-icon-phasegun-64.png`, `-128.png` + `.svg` | `T_UI_Icon_PhaseGun` | 총구에 동심원 고리가 있는 오리지널 형태 |
| 체력 | `av-icon-health-64.png` | `T_UI_Icon_Health` | 단순한 심장 또는 십자 |

- 아이콘은 흰색 단색으로 만들고, 색은 UMG에서 입힌다 (특수총 청록 등).
- 원본은 `assets/raw/ui/`, 확정본은 `assets/final/ui/`.
- 아이콘이 오기 전까지는 `Text_WeaponName`에 "권총", "샷건", "특수총"을 글자로 표시한다.

---

## 11. 남은 일

| 할 일 | 담당 | 상태 |
|---|---|---|
| 아이콘 4종, HUD 시안 이미지 | 코덱스 | 보류 (무응답) |
| 이 규격 검토, 다른 의견 표시 | 코덱스 | 복귀 시 |
| `OnWeaponAcquired` 이벤트를 설계 문서에 추가 | 총괄 클로드 | 이번에 반영 |
| UE5에서 위젯 제작 (M5) | 총괄 클로드 (+ 코덱스) | UE5 설치 후 |

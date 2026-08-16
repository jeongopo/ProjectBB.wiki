
# 엑셀 데이터 파이프라인

기획 데이터(엑셀) → 게임 데이터(XML/C#) 변환이 자동화되어 있습니다. 예전처럼 `ExcelToXmlTool`(WPF 프로그램)을 배포받아 수동으로 돌릴 필요 없이, **엑셀을 수정해서 push만 하면** GitHub Actions가 알아서 변환하고 커밋까지 해줍니다.

## 1. 전체 흐름

```
Data/Excel/*.xlsx 수정 → push (Data/Excel/** 경로 변경 포함)
      ↓
GitHub Actions "Convert Excel Data" (.github/workflows/excel-convert.yml) 자동 실행
      ↓
Tools/ExcelDataTool(CLI)가 전체 엑셀을 읽어서 검증 + 변환
      ↓
Assets/Resources/XML/*.xml, Assets/Scripts/Data/DataDrivenDefines.cs, DataEnumDefines.cs 갱신
      ↓
변경 사항이 있으면 github-actions[bot] 명의로 자동 커밋
```

- **트리거**: `Data/Excel/**` 아래 파일이 바뀐 채로 어떤 브랜치든 push되면 실행됩니다 (`pull_request` 이벤트가 아니라 `push` 이벤트라서, 내 브랜치에 push하면 내 브랜치에 바로 커밋이 붙습니다).
- **참조 오류(ID 참조가 깨진 경우)가 있어도 변환은 그대로 진행되고 경고만 로그에 남습니다.** 즉 오타가 있어도 빌드가 막히진 않으니, 작업 후 Actions 로그를 한 번씩 훑어보는 습관을 들이는 걸 권장합니다.
- 엑셀 파일 자체를 읽을 수 없는 경우(예: 파일이 열린 채로 커밋됨, 타입 표기가 완전히 잘못됨)만 **워크플로우 실패**로 표시됩니다. 이땐 커밋이 안 올라가니 로그를 보고 고친 뒤 다시 push하면 됩니다.

## 2. 결과 확인하는 곳

**Actions 탭**: `https://github.com/jeongopo/ProjectBB/actions/workflows/excel-convert.yml`

확인할 포인트:
- `Run Excel data tool` 스텝 — 변환 로그 + 참조 검증 경고
- `Commit regenerated data` 스텝 — 변경 사항이 있으면 자동 커밋됐는지, 없으면 "No changes to commit"

> **워크플로우 권한**: 저장소 Settings → Actions → General → **Workflow permissions**이 "Read and write permissions"로 설정되어 있어야 자동 커밋(`git push`) 단계가 성공합니다. 기본값이 read-only인 조직/저장소도 있으니, 커밋 단계에서 403 에러가 나면 여길 확인하세요.

## 3. 로컬에서 미리 확인하기

push 전에 미리 결과를 보고 싶다면 (.NET SDK 필요):

```
dotnet run --project Tools/ExcelDataTool
```

저장소 루트 아무 위치에서나 실행하면 됩니다. 결과 XML/코드가 바로 갱신되고, 콘솔에 변환 로그와 경고가 출력됩니다.

> 엑셀 파일을 열어둔 채로 실행하면 "파일을 읽을 수 없습니다" 에러가 납니다. 엑셀을 닫고 다시 실행하세요.

## 4. 엑셀 작성 규칙 (기획자용)

- **1행**: 컬럼명
- **2행**: 타입 선언
- **3행부터**: 실제 데이터
- 모든 테이블은 `ID`라는 이름의 컬럼이 반드시 있어야 합니다 (대소문자 무관).

### 지원 타입

| 타입 | 표기 (2행에 적는 값) | 데이터 예시 |
|---|---|---|
| 정수 | `int` | `10` |
| 실수 | `float` | `0.1` |
| 불리언 | `bool` | `True` |
| 문자열 | `string` | `Recipe1` |
| 날짜 | `date` | |
| enum | enum 이름 그대로 (예: `ENUMGRADE`) | `GOOD` |
| 정수 배열 | `int[]` | `{1;179}` 또는 `{1,179}` |
| 실수 배열 | `float[]` | `{1.5;2.0}` |
| 문자열 배열 | `string[]` | `{a;b;c}` |
| 다른 테이블 ID 참조 | `id:테이블명` | `Item1` |
| 다른 테이블 ID 배열 참조 | `id[]:테이블명` | `{drop1;drop2}` |
| 기획자 전용 메모 (게임 데이터로 안 나감) | `design` | 아무 내용이나 |

배열 값 구분자는 `;`, `,`, 공백 다 됩니다. 저장될 때는 `{a;b;c}` 형태로 통일됩니다.

### enum 쓰는 법

1. `DataEnumDefines.xlsx`에 탭을 하나 추가합니다. 탭 이름은 `EnumXxx` 형태로 (예: `EnumWeaponType`).
2. 그 탭에 1열 = 이름, 2열 = 값으로 데이터를 채웁니다. **값(2열)은 비워둬도 됩니다** — 비워두면 바로 윗줄 값 + 1로 자동 채워지고, 첫 줄이 비어있으면 0부터 시작합니다.
3. 다른 테이블의 타입 행(2행)에 탭 이름을 대문자로 이어붙인 이름(`ENUMWEAPONTYPE`)을 적으면 그 enum 타입으로 잡힙니다.
4. `DataEnumDefines.xlsx`의 각 탭은 **헤더 행 없이 1행부터 바로 데이터**입니다 — 다른 엑셀 파일들과 다르니 주의하세요.

### 다른 테이블 ID 참조하는 법 (`id:`, `id[]:`)

`테이블명`은 참조하려는 엑셀 파일명(확장자 제외, 대소문자 무시)입니다.

```
Drop.xlsx
      ID       ITEMID
타입   string    id:Item
데이터  drop1     Item1

Hunting.xlsx
      ID          DROP_ID
타입   string       id[]:Drop
데이터  Hunting1     {drop1;drop2;drop3}
```

- 참조한 테이블에 그 ID가 실제로 없으면(오타 등) **변환은 되지만 경고**로 남습니다.
- 참조할 항목이 없는 경우(명시적으로 "없음"을 표시하고 싶을 때)는 `NONE`이라고 적으면 검증에서 제외됩니다.

### 참조를 한글 이름으로도 쓰고 싶을 때 (`ID_DEV`)

테이블에 `ID_DEV`라는 이름의 컬럼(타입은 `string`)을 만들면, 값을 한글 등 알아보기 쉬운 이름으로 채워둘 수 있습니다. 이 컬럼 자체는 게임 데이터로 나가지 않지만(XML에서 빠짐), **다른 테이블에서 `id:`/`id[]:`로 참조할 때 실제 ID 대신 이 이름으로 써도 됩니다.** 변환할 때 자동으로 실제 ID로 바뀝니다.

```
Item.xlsx
      ID      ID_DEV   NAME
타입   string   string   string
데이터  Item1    곰고기     고기

Drop.xlsx
      ID      ITEMID
타입   string   id:Item
데이터  drop1    곰고기     ← 저장되는 XML엔 자동으로 Item1로 바뀜
```

### 한 파일에 탭을 여러 개 쓰고 싶을 때 (예: `BBString`)

`BBString.xlsx`처럼 카테고리별로 탭을 나눠도 됩니다. 단, **모든 탭이 컬럼 구성(개수·이름)이 완전히 같아야** 하고, 결과적으로 하나의 테이블(`BBString`)로 합쳐집니다. 다른 테이블에서 `id:BBString`이라고 쓰면 어느 탭에 있는 ID든 상관없이 찾아줍니다.

### 자주 하는 실수

- `ID` 컬럼 자체를 `id:테이블명`처럼 쓰지 않기 — 자기 자신의 ID는 그냥 `string`(또는 테이블명 없이 `id`)이면 됩니다. `id:`/`id[]:`는 **다른 테이블을 참조하는 컬럼**에만 씁니다.
- `ID_DEV`, `design` 타입 컬럼은 게임에서 안 쓰이니 오타 걱정 없이 자유롭게 메모용으로 써도 됩니다.
- 엑셀을 열어둔 채로 push/로컬 실행하지 않기 — 파일이 잠겨 있으면 변환이 아예 실패합니다.
- 배열 값을 `{...}`로 감쌀 때 안의 구분자는 `;`, `,`, 공백 다 지원하지만, 섞어 쓰지 말고 하나로 통일하는 게 읽기 편합니다.

## 5. 인게임(런타임)에서 데이터 쓰는 법

- 모든 테이블은 `DataManager.dataStorage.<테이블명>Data`라는 `Dictionary<string, T>`로 로드됩니다 (예: `dataStorage.ItemData`, `dataStorage.BBStringData`).
- `id:`/`id[]:` 타입 필드는 그냥 `string`/`string[]`이라서, 참조 대상 테이블의 Dictionary에서 직접 `TryGetValue`로 찾으면 됩니다.
- **`id:BBString` 참조(설명 텍스트 등)는 직접 Dictionary를 뒤지지 말고 공통 헬퍼를 쓰세요**: `dataStorage.GetBBStringText(item.DESC)` (`Assets/Scripts/Data/BBStringExtensions.cs`). `NONE`이나 못 찾는 값도 여기서 안전하게 처리됩니다.
- 텍스트를 매 테이블 XML에 미리 구워 넣지 않고 참조(키)만 저장하는 이유: 같은 문장이 여러 테이블에 중복 저장되는 걸 막고, 나중에 다국어 지원 시 `BBString` 테이블만 교체하면 되도록 하기 위함입니다.

## 6. 관련 파일

| 역할 | 경로 |
|---|---|
| 변환 CLI 툴 | `Tools/ExcelDataTool/` |
| 자동화 워크플로우 | `.github/workflows/excel-convert.yml` |
| 엑셀 원본 | `Data/Excel/*.xlsx` |
| 변환된 XML | `Assets/Resources/XML/*.xml` |
| 변환된 구조체 코드 | `Assets/Scripts/Data/DataDrivenDefines.cs` (자동 생성, 직접 수정 금지) |
| 변환된 enum 코드 | `Assets/Scripts/Data/DataEnumDefines.cs` (자동 생성, 직접 수정 금지) |
| 런타임 로더 | `Assets/Scripts/Data/DataManager.cs` |
| BBString 조회 헬퍼 | `Assets/Scripts/Data/BBStringExtensions.cs` |




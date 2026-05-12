# 인증 / 외부시험 KPI 대시보드

Google Sheets에 입력한 인증/외부시험 데이터를 자동으로 읽어와 KPI 대시보드로 표시합니다.

- **호스팅**: Vercel (무료)
- **저장소**: GitHub (무료)
- **데이터**: Google Sheets (무료)
- **빌드 도구**: 불필요 (HTML 한 파일)

---

## 1단계 — Google Sheets 만들기

1. [sheets.new](https://sheets.new) 접속 → 새 스프레드시트 생성
2. 이름 변경: `인증_KPI_관리대장` (또는 원하는 이름)
3. 첫 번째 행에 아래 13개 컬럼 헤더를 그대로 입력:

```
프로젝트명 | 모델명 | 인증/시험 종류 | 세부 규격 | 인증기관 | 진행상태 | 긴급여부 | 시작일 | 완료예정일 | 완료일 | 시험결과 | 실제비용 | 통화 | 환율
```

> 💡 `template.csv` 파일을 다운로드해서 시트에 붙여넣으면 헤더가 자동으로 들어갑니다.

### 입력 규칙

| 컬럼 | 허용값 |
|---|---|
| 진행상태 | `예정` / `진행중` / `완료` / `보완` / `재시험` |
| 긴급여부 | `일반` / `긴급` |
| 시험결과 | `합격` / `불합격` / `보완요청` (완료 시에만) |
| 통화 | `KRW` / `USD` / `EUR` / `JPY` / `CNY` |
| 환율 | KRW면 `1`, USD면 `1350` 식으로 1단위당 원화 |
| 날짜 | `YYYY-MM-DD` 형식 (예: `2026-04-03`) |
| 실제비용 | 숫자만 (콤마 없이) |

> 자동계산되는 항목 — **시트에 입력하지 마세요**:
> - 소요기간, 지연여부, 원화환산 → 대시보드가 자동으로 계산합니다.

---

## 2단계 — 시트를 웹에 게시

1. Google Sheets에서 **파일 → 공유 → 웹에 게시** 클릭
2. **링크** 탭에서:
   - 형식 → **쉼표로 구분된 값 (.csv)**
   - 시트 → **전체 문서** (또는 데이터가 있는 시트)
3. **게시** 버튼 클릭 → 확인
4. 표시되는 URL을 복사 — 아래 형태입니다:

```
https://docs.google.com/spreadsheets/d/e/2PACX-1vXXXXXXXXXX/pub?output=csv
```

> ⚠ 이 URL을 아는 사람은 누구나 데이터를 읽을 수 있습니다.
> 사내 정보가 민감하다면 Vercel 비밀번호 보호 (4단계 참고)를 켜세요.

---

## 3단계 — 코드에 URL 붙이기

`index.html` 파일을 GitHub 웹 에디터(또는 어디서든)에서 열고 상단 `CONFIG`를 수정:

```js
const CONFIG = {
  SHEET_CSV_URL: 'https://docs.google.com/spreadsheets/d/e/.../pub?output=csv',
  AUTO_REFRESH_MIN: 5,
};
```

저장하면 끝.

---

## 4단계 — GitHub에 올리고 Vercel에 배포

### GitHub

1. [github.com](https://github.com) 가입 (무료)
2. **New repository** → 이름 입력 (예: `cert-kpi-dashboard`) → **Public** 또는 **Private** → Create
3. 저장소 페이지에서 **Add file → Upload files** → `index.html`을 끌어다 놓기 → Commit

### Vercel

1. [vercel.com](https://vercel.com) → **Continue with GitHub**으로 가입
2. **Add New → Project**
3. 방금 만든 저장소 옆 **Import** 클릭
4. 설정 그대로 두고 **Deploy** 클릭
5. 30초~1분 후 `https://[프로젝트명].vercel.app` URL 발급 — 끝!

### (선택) 비밀번호 보호

Vercel 대시보드 → 프로젝트 선택 → **Settings → Deployment Protection** → **Password Protection** 활성화.

---

## 평소 사용법

- **데이터 추가/수정** → Google Sheets에서 직접 입력 → 사이트 새로고침하면 즉시 반영
- **디자인/기능 수정** → GitHub 저장소에서 `index.html` 수정 후 commit → Vercel이 자동 재배포 (1분 이내)
- **사이트 주소 공유** → Vercel URL 그대로 공유

---

## 문제 해결

**Q. "데모 데이터를 표시 중입니다" 배너가 계속 뜸**
A. `index.html`의 `SHEET_CSV_URL`이 비어있거나 잘못됐습니다. 2단계에서 복사한 URL이 정확한지, `output=csv`로 끝나는지 확인하세요.

**Q. 데이터가 추가됐는데 사이트가 안 바뀜**
A. Google Sheets의 게시 URL은 캐시되어 1~5분 지연될 수 있습니다. 새로고침 버튼을 누르거나 5분 기다리세요.

**Q. 시트 컬럼 순서를 바꿔도 되나요?**
A. 네. 코드는 컬럼명 기준으로 읽기 때문에 순서는 상관없습니다. 단, **컬럼명은 정확히 일치**해야 합니다 (`프로젝트명`, `완료예정일` 등).

**Q. 컬럼을 추가하고 싶어요**
A. 시트에 추가하는 건 자유입니다 (대시보드는 정의된 컬럼만 사용). 새 컬럼을 차트에 반영하려면 코드 수정이 필요합니다.

**Q. 한 번에 몇 건까지 표시 가능한가요?**
A. 수천 건도 문제 없습니다. Google Sheets 자체는 1천만 셀까지, 이 대시보드는 수천 행 단위로 모두 메모리에 올려서 즉시 필터링/계산합니다.

---

## 비용

전부 무료입니다.

- Google Sheets: 무료 (Drive 15GB 안에서 무제한)
- GitHub: 무료 (개인 저장소 무제한)
- Vercel Hobby: 무료 (월 100GB 트래픽 — 사내 사용 충분)

도메인을 직접 연결하고 싶다면 도메인 비용만 별도 (연 1~2만원).

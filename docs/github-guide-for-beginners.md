# GitHub 사용법 for 초보자 🐣

GitHub을 **"버전 기록이 남는 공유 폴더"** 라고 생각하면 쉽습니다.
이 문서는 이 저장소(`db-inc-prompt`)를 예로 들어 꼭 필요한 단어 6개만 설명합니다.

---

## 1. 핵심 단어 6개

| 단어 | 쉬운 말 | 이 저장소에서는 |
|---|---|---|
| **Repository (저장소, repo)** | 프로젝트 폴더 하나 | `db-inc-prompt` 전체 |
| **Commit (커밋)** | "저장 + 메모" 한 번 | "PM 프롬프트 3개 추가" 같은 기록 |
| **Branch (브랜치)** | 원본을 건드리지 않는 **연습장 복사본** | `main` = 원본, `setup/initial-structure` = 연습장 |
| **Pull Request (PR)** | "연습장 내용을 원본에 합쳐도 될까요?" 하는 **검토 요청서** | 바뀐 파일을 한눈에 비교해서 볼 수 있음 |
| **Merge (머지)** | 검토가 끝난 연습장을 원본에 **합치기** | 초록색 *Merge pull request* 버튼 |
| **Issue (이슈)** | **할 일 메모 / 체크리스트** | "다음 주 ○○사 강의 준비" |

> 💡 `main` 브랜치에 있는 내용이 GitHub Pages로 공개되는 **최종본**입니다. 그래서 바로 `main`을 고치기보다 브랜치 → PR → Merge 순서를 추천합니다.

---

## 2. 하루 작업 흐름 (웹 화면만으로)

```
① Issue 만들기 (할 일 적기)
      ↓
② 파일 추가/수정 → "Create a new branch" 선택 후 Commit
      ↓
③ Pull Request 만들기 (무엇을 바꿨는지 적기)
      ↓
④ Files changed 탭에서 바뀐 내용 확인
      ↓
⑤ Merge → Issue 닫기
```

### ① Issue 만들기
1. 저장소 위쪽 **Issues** 탭 → **New issue**
2. 템플릿 선택: `강의 준비` / `프롬프트 추가` / `블로그 글`
3. 내용 채우고 **Submit new issue**

### ② 파일 올리기 / 고치기
- **새 파일 올리기:** 폴더 들어가기 → **Add file → Upload files** → 파일 끌어다 놓기
- **기존 파일 고치기:** 파일 클릭 → 연필(✏️) 아이콘
- 저장할 때 나오는 **Commit changes** 창에서
  - 메시지: `PM 과정 프롬프트 3개 추가` 처럼 무엇을 했는지 한 줄
  - **Create a new branch for this commit and start a pull request** 선택 ✅

### ③ Pull Request 만들기
- ②에서 브랜치를 선택했다면 PR 화면이 자동으로 열립니다.
- 템플릿에 맞춰 "무엇을 바꿨는지" 체크하고 **Create pull request**
- 설명에 `Closes #3` 이라고 쓰면 머지할 때 3번 이슈가 자동으로 닫혀요.

### ④ 확인하기
- **Files changed** 탭: 초록색 = 추가된 줄, 빨간색 = 지워진 줄

### ⑤ Merge
- **Merge pull request → Confirm merge**
- 끝나면 **Delete branch** 눌러 연습장 정리 (기록은 남아요)

---

## 3. 자주 묻는 질문

**Q. 잘못 머지했어요!**
PR 화면의 **Revert** 버튼을 누르면 되돌리는 PR이 새로 만들어집니다. GitHub은 모든 기록이 남아서 웬만하면 되돌릴 수 있어요.

**Q. 공개(Public)와 비공개(Private)는 뭐가 달라요?**
Public은 인터넷의 누구나 볼 수 있습니다. 고객사 자료는 Private 저장소에 두세요. (Settings → General → 맨 아래 *Danger Zone* 에서 바꿀 수 있지만, Pages 공개가 꺼질 수 있으니 주의)

**Q. GitHub Pages 주소는 어디서 봐요?**
**Settings → Pages** 에 나오는 `https://dorothy-1004.github.io/db-inc-prompt/` 형태의 주소입니다. `main`에 머지하면 1~2분 뒤 반영됩니다.

**Q. 라벨(Label)은 뭐예요?**
이슈·PR에 붙이는 색깔 스티커입니다. 추천 라벨은 [`.github/labels.md`](../.github/labels.md) 에 있어요.

---

## 4. 더 익숙해지면
- **GitHub Desktop** 앱: 내 컴퓨터 폴더와 GitHub을 버튼으로 동기화
- **Projects** 탭: 이슈를 칸반 보드로 관리 (강의 일정 관리에 좋아요)
- **Claude에게 맡기기:** "이 프롬프트를 prompts/에 정리해서 PR 열어줘" 처럼 요청하면 됩니다.

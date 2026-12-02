# Living With Sister: Monochrome Fantasy 한글패치 v1.0

> 흑백 삽화의 멋은 음미하고, 길드의 장부와 전투 명령은 한글로 읽으시와요. 본 영애라면 치열한 전투 중에 사전부터 펼치는 낭비는 사양하겠답니다.

Windows Steam판을 위한 첫 한국어 패치랍니다. 타이틀 메뉴, 대화창 이름표, 길드 상태창과 전투 아이콘을 원본 그림과 배치에 어울리도록 손질했사와요.

## 다운로드

- **Kagura 공식 EN v6 패치를 기본 게임에 적용하셨다면:** [Kagura EN v6용 한글 완역판 ZIP](https://github.com/wwaa1928/living-with-sister-korean-patch/releases/download/v1.0/Living_With_Sister_Korean_Kagura_v6_Full_v1.0_KO_UI.zip)을 받으시와요.
- **Steam으로 게임만 설치하셨다면:** [Steam 기본판용 한글패치 ZIP](https://github.com/wwaa1928/living-with-sister-korean-patch/releases/download/v1.0/Living_With_Sister_Korean_v1.0.zip)을 받으시와요.

두 ZIP을 겹쳐 설치하지 마시와요. 배급사 공식 패치, 원본 게임 아카이브, 실행 파일, 저장 파일은 완역판 ZIP에 들어 있지 않답니다.

## Kagura 완역판 설치

1. 게임을 완전히 닫고 [Kagura 공식 패치 페이지](https://www.kaguragames.com/product/living-with-sister-monochrome-fantasy-patch/)의 EN v6 패치를 **기본 게임(BaseGame)**에 먼저 적용하시와요. 확장 DLC판은 이 한글패치의 설치 대상이 아니랍니다.
2. Python이 없다면 [Python 공식 Windows 다운로드](https://www.python.org/downloads/windows/)에서 **Python 3.10 이상과 `py` 실행 도구**를 설치하시와요.
3. 위에서 받은 **Kagura 완역판 ZIP**을 오른쪽 클릭하고 **모두 추출…**을 누르시와요. 풀린 폴더에서 **`Install_Korean_Patch.cmd`**를 두 번 클릭하시와요. 확장자가 숨겨져 있으면 `Install_Korean_Patch`로 보인답니다.
4. 검은 창에 나온 게임 폴더가 맞으면 **Enter**를 누르시와요. 경로가 다르거나 나타나지 않으면 Steam **라이브러리**에서 게임을 오른쪽 클릭하고 **관리 → 로컬 파일 보기**를 누르시와요. `Game.exe`와 `Data` 폴더가 보이는 창에서 **Alt+D**, **Ctrl+C** 순서로 눌러 주소를 복사하고, 검은 창에 붙여넣은 뒤 **Enter**를 누르시와요.
5. **‘한글패치 1.0 설치 완료’**가 나오면 Steam에서 게임을 실행하시와요. 설치기는 `Save` 폴더를 바꾸지 않는답니다.

- **Python이 필요하다고 나오면** Python 3.10 이상을 설치한 뒤 창을 닫았다가 설치 파일을 다시 여시와요.
- **공식 파일과 일치하지 않는다고 나오면** 이미 다른 패치가 적용됐거나, 대상이 Expansion DLC판일 수 있답니다. 선택한 게임 폴더와 공식 EN v6 기본 게임 적용 여부부터 확인하시와요.
- **액세스가 거부됐을 때만** 게임을 닫은 상태에서 `Install_Korean_Patch.cmd`를 오른쪽 클릭하고 **관리자 권한으로 실행**을 선택하시와요.

완역판은 번역 대상 대사와 선택지를 일본어 원문과 대조했사와요. 기본·길드·전투·모험 도움말도 한글로 읽을 수 있답니다. 보존 대상 장면은 배급사 원문 그대로이며, 영어 로고와 일부 전투 표제는 유지했사와요.

## Steam 기본판 설치

아래 방법은 **Kagura 공식 패치를 설치하지 않은 Steam 기본판**에만 쓰시와요.

1. 위 링크를 누르고 파일 탐색기에서 **다운로드** 폴더를 여시와요.
2. `Living_With_Sister_Korean_v1.0.zip`을 오른쪽 클릭하고 **모두 추출…**을 누르시와요. Windows에 따라 **압축 풀기**로 보일 수 있답니다. [Windows 압축 풀기 도움말](https://support.microsoft.com/ko-kr/windows/experience/storage-filemanagement/zip-and-unzip-files)도 참고하시와요.
3. 압축을 풀어 생긴 폴더를 여시와요. 안에 **`Install_Korean_Patch.ps1`**, `manifest.json`, `Delta`, `UI`가 보이면 올바른 폴더랍니다. 파일 끝의 `.ps1`이 숨겨져 있으면 `Install_Korean_Patch`로 보인답니다.

### 1. Steam에서 게임 폴더 열기

게임이 켜져 있다면 먼저 종료하시와요. Steam **라이브러리**에서 게임을 오른쪽 클릭하고 **속성 → 설치된 파일 → 찾아보기**를 누르시와요. **`Game.exe`**(또는 `Game`)와 **`Data`**가 보이는 창이 게임 폴더랍니다. 이 창은 다음 단계에서 쓸 테니 열어 두시와요.

### 2. 설치 명령 실행

1. **압축을 푼 폴더 창**으로 돌아가시와요. 창 맨 위의 주소 표시줄을 클릭하고 `powershell`이라고 입력한 다음 **Enter**를 누르시와요.
2. 열린 PowerShell에 아래 **한 줄 전체**를 복사해 붙여넣고 **Enter**를 누르시와요. `Ctrl+V`가 안 되면 PowerShell 창 안에서 마우스 오른쪽 버튼을 눌러 붙여넣으시와요.

```powershell
$game = (Read-Host '게임 폴더 주소를 붙여넣고 Enter').Trim().Trim('"'); Unblock-File -LiteralPath .\Install_Korean_Patch.ps1; powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\Install_Korean_Patch.ps1 -GamePath $game
```

3. **게임 폴더 주소**를 묻는 문구가 나오면, Steam으로 연 **게임 폴더 창**으로 전환하시와요. **Alt+D**를 누르면 맨 위 주소가 선택된답니다. **Ctrl+C**로 복사하고 PowerShell 창으로 돌아와 붙여넣은 뒤 **Enter**를 누르시와요.
4. `Korean patch v1.0 installed.`가 나오면 설치가 끝난 것이와요. PowerShell을 닫고 Steam에서 **플레이**를 눌러 타이틀 메뉴가 한글인지 확인하시와요. `Save` 폴더는 설치기가 건드리지 않는답니다.

### Steam 기본판 설치가 막히면

- **`Install_Korean_Patch.ps1`을 찾을 수 없다고 나오면** ZIP을 전부 풀었는지 확인하고, 설치 파일이 실제로 보이는 폴더에서 ‘설치 명령 실행’ 단계부터 다시 시작하시와요.
- **`Select the Steam installation folder`가 나오면** 주소를 잘못 복사한 것이와요. 다운로드 폴더나 게임 안의 `Data` 폴더가 아니라, `Game.exe`와 `Data`가 나란히 보이는 폴더 주소를 넣으시와요.
- **`Access denied` 또는 ‘액세스가 거부되었습니다’가 나오면** 아래 한 줄을 같은 PowerShell에 붙여넣고 **Enter**를 누르시와요. Windows가 묻는 창에서 **예**를 선택하고, 새 PowerShell에서 설치 명령을 다시 실행하시와요. 권한 오류가 없었다면 이 단계는 필요 없답니다.

  ```powershell
  Start-Process powershell.exe -Verb RunAs -WorkingDirectory (Get-Location).Path
  ```

- **`Unsupported or previously modified Steam file`이 나오면** 게임을 닫고 Steam에서 **속성 → 설치된 파일 → 게임 파일 무결성 검사**를 끝낸 뒤 다시 설치하시와요. 예전 패치가 직접 추가한 `BasicData`·`MapData` **폴더**는 Steam이 지우지 않을 수 있답니다. 예전 패치에서 추가한 것이 분명할 때만 해당 폴더를 게임 밖으로 옮기시와요. 이름이 비슷한 `.wolf` 파일이나 `Save` 폴더는 지우지 마시와요. [Steam 고객지원 안내](https://help.steampowered.com/ko/faqs/view/3978-072C-18DF-FBF9)도 있답니다.
- **`Korean patch v1.0 is already installed.`가 나오면** 이미 같은 버전이 설치됐다는 뜻이와요. Steam에서 바로 실행하시와요.

## Steam 기본판 패치 v1.0에 담은 것

- 일본어 대화창 이름표 **934곳**을 기존 인명과 호칭에 맞춰 다듬었답니다.
- 상단 요약창과 길드 상세창에 한글 라벨을 얹고, 스킬 버튼·표식 **25종**과 전투 아이콘 **10종**의 일본어를 한글화했사와요.
- 타이틀의 원본 로고와 흑백 그림을 살리고, 한글 메뉴와 시작 조작 안내를 담았답니다.
- `Items List`, `Message`, `Pt`, `EX`, `UP`처럼 원래 있던 영어 표기는 유지했사와요.

## 검증한 범위

- **Kagura 완역판:** Steam판에서 새 게임부터 4일차 첫 실전까지 진행했사와요. 대화 이름표, 상단 요약창, 길드 상태창, 아이템 목록, 한글 전투 도움말과 실전 공격·방어 카드, 피해 기록, 전투 후 능력치 갱신을 확인했답니다.
- **Steam 기본판:** GitHub에서 내려받은 ZIP을 실제 Steam 설치 폴더에 적용했사와요. 게임 데이터 파일 두 개와 한글 UI **47개**가 배포본과 일치했고, 설치 중 저장 파일은 바뀌지 않았답니다.

Steam 기본판에서 이전 저장을 불러오면 일본어 요약창이 잠깐 보였다가 한글로 갱신될 수 있사와요. 한숨 돌리고 화면이 갱신되는지 먼저 살피시와요.

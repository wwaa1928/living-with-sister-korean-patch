# Living With Sister: Monochrome Fantasy 한글패치 v1.0

> 흑백 삽화의 멋은 음미하고, 길드의 장부와 전투 명령은 한글로 읽으시와요. 본 영애라면 치열한 전투 중에 사전부터 펼치는 낭비는 사양하겠답니다.

Steam판을 위한 첫 한국어 패치랍니다. 타이틀 메뉴부터 대화창 이름표, 길드 상태창과 전투 아이콘까지, 원본 그림과 수치 배치에 어울리도록 손질했사와요.

## 다운로드

[한글패치 v1.0 ZIP 받기](https://github.com/wwaa1928/living-with-sister-korean-patch/releases/download/v1.0/Living_With_Sister_Korean_v1.0.zip)

ZIP에는 설치 스크립트, 한글화 변경분과 UI만 들어 있사와요. 원본 게임은 Steam에 따로 설치되어 있어야 한답니다.

## 설치

1. 게임을 완전히 종료하시와요.
2. ZIP을 전부 푼 뒤, 압축을 푼 폴더에서 PowerShell을 여시와요.
3. 아래 명령을 실행하시와요. 다른 위치에 게임을 설치하셨다면 `-GamePath` 뒤를 `Game.exe`가 있는 폴더로 바꾸시와요.

```powershell
Unblock-File -LiteralPath .\Install_Korean_Patch.ps1
powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\Install_Korean_Patch.ps1 -GamePath "C:\Program Files (x86)\Steam\steamapps\common\Living With SIster Monochrome Fantasy"
```

설치기는 Steam 원본과 해시가 일치할 때만 패치를 적용하고, `Save` 폴더는 건드리지 않는답니다. 이전 패치나 게임 업데이트 때문에 해시가 다르다는 오류가 나면 Steam에서 게임 파일 무결성을 확인하시와요. 쓰기 권한 오류가 날 때만 관리자 권한 PowerShell에서 다시 실행하시와요.

## v1.0에 담은 것

- 일본어 대화창 이름표 **934곳**을 기존 인명과 호칭에 맞춰 다듬었답니다.
- 상단 요약창과 길드 상세창에 한글 라벨을 얹고, 스킬 버튼·표식 **25종**과 전투 아이콘 **10종**의 일본어를 한글화했사와요.
- 타이틀의 원본 로고와 흑백 그림을 살리고, 한글 메뉴와 시작 조작 안내를 담았답니다.
- `Items List`, `Message`, `Pt`, `EX`, `UP`처럼 원래 있던 영어 표기는 유지했사와요.

## 검증한 범위

배포 ZIP을 깨끗한 Steam 원본 복제본에 적용해, 복원된 게임 데이터의 내부 항목 **158개**와 한글 UI **47개**가 기존 검증본과 일치하는지 해시를 대조했답니다. 기존 검증본에서는 한글 타이틀에서 이어하기로 들어가 대화창 이름표, 상단 요약창, 아이템 목록을 확인했사와요. 길드 상세창 두 종류와 전투 아이콘 10종도 게임 내 별도 경로에서 화면 표시를 확인했답니다.

이전 저장을 불러오면 일본어 요약창이 잠깐 보였다가 한글로 갱신될 수 있사와요. 한숨 돌리고 화면이 갱신되는지 먼저 살피시와요.

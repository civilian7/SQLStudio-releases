# SQLStudio 릴리스

SQLStudio(SQL 편집·DB 도구) **배포판 전용 저장소**입니다. 소스 코드는 이 저장소에 없습니다(비공개).
새 판은 [Releases](../../releases)에 올라오며, 앱의 **도움말 > 업데이트 확인**이 이 저장소의 최신 릴리스를 읽습니다.

## 설치

- **포터블 zip** `SQLStudio-<판>-win-x64.zip`: 원하는 폴더에 풀고 `SQLStudio.exe`를 실행합니다. 쓸 수 있는 폴더(예: `%LOCALAPPDATA%\Programs\SQLStudio`)에 두면 앱 안에서 자동 업데이트가 됩니다.
- **설치 프로그램** `SQLStudio-<판>-win-x64-setup.exe`(있는 판만): 기본은 사용자 단위 설치입니다. 모든 사용자용(Program Files)으로 설치하면 앱 안 자동 업데이트 대신 릴리스 페이지를 엽니다.
- 요구 사항: Windows 10 1809 이상, x64.

## 무결성 확인

각 릴리스에는 `SHA256SUMS`가 있고, 서명된 판에는 `SHA256SUMS.sig`(Ed25519)도 있습니다.

```powershell
# 해시 확인
(Get-FileHash .\SQLStudio-<판>-win-x64.zip -Algorithm SHA256).Hash.ToLower()
# → SHA256SUMS 의 같은 이름 줄과 같아야 합니다
```

앱은 업데이트할 때 해시를 반드시 확인하고, 설정 > 업데이트에 서명 공개 키가 있으면 서명도 반드시 확인합니다.

## 보안

- 앱이 업데이트를 확인할 때 보내는 정보는 `User-Agent: SQLStudio/<판>`뿐입니다(계정·토큰·기기 정보 없음).
- 받은 파일은 검증이 끝나기 전에는 실행하지 않으며, 덮어쓰기는 앱이 끝난 뒤 지금 판이 합니다. 실패하면 모두 되돌립니다.
- 실행 파일에 코드 서명이 없는 판은 Windows SmartScreen·백신 경고가 날 수 있습니다.
- 보안 문제는 공개 이슈 대신 저장소 소유자에게 직접 알려 주세요.

## 라이선스 고지

SQLStudio 사용 조건과 포함된 오픈소스 구성 요소의 라이선스는 배포 zip 안 `LICENSES\` 폴더와 앱의 **도움말 > 오픈소스 라이선스**에 있습니다.

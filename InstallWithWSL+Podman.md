# WSL2 수동 설치 및 배포판 설정 가이드

### 1. WSL2 기본 구성 요소 설치

먼저 아래 공식 문서의 **Step 1부터 Step 5까지** 차례대로 진행하여 WSL2 실행 환경을 구축합니다.

* **공식 가이드:** [WSL 수동 설치 단계](https://learn.microsoft.com/en-us/windows/wsl/install-manual)

### 2. 배포판(Distribution) 다운로드

공식 문서 내의 **"Downloading distributions"** 섹션으로 이동하여 원하는 배포판을 다운로드합니다.

* 다운로드 시 `~.AppxBundle` 형식의 파일이 생성됩니다.

### 3. 파일 압축 해제 (1단계)

다운로드한 파일의 확장자를 변경하여 내부 파일을 추출합니다.

1. 파일명을 `~.AppxBundle` → `~.zip`으로 변경합니다.
2. 압축을 풀면 여러 파일 중 `~x64.appx` 파일이 나타납니다.

### 4. 파일 압축 해제 (2단계) 및 실행

추출된 appx 파일에서 실제 실행 파일을 꺼냅니다.

1. `~x64.appx` 파일의 확장자를 다시 `~.zip`으로 변경합니다.
2. 압축을 풀면 `ubuntu.exe` (또는 해당 배포판 이름의 exe) 파일이 나옵니다.
3. 해당 **exe 파일을 실행**하여 설치를 시작합니다.

### 5. 사용자 계정 생성

설치 창이 뜨면 안내에 따라 리눅스에서 사용할 아이디와 비밀번호를 설정합니다.

```bash
Enter new UNIX username: [사용자ID 입력]
New password: [비밀번호 입력]

```

### 6. 버전 확인 및 전환

설치가 완료되면 `exit`를 입력해 종료한 뒤, Windows 터미널(PowerShell)에서 버전을 확인합니다.

* **버전 확인:** `wsl -l -v`
* **버전 2로 변경 (필요 시):** 가끔 VERSION이 1로 표시될 경우 아래 명령어를 입력합니다.
```powershell
wsl --set-version Ubuntu 2

```



---

> [!IMPORTANT]
> **핵심 파일 안내**
> `ubuntu.exe`와 동일한 폴더에 생성되는 **`ext4.vhdx`** 파일이 해당 WSL의 모든 데이터가 담긴 **본체(가상 하드 디스크)**입니다. 이 폴더를 이동하거나 삭제하지 않도록 주의하세요.
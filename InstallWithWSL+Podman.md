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

---

# Podman 설치 및 DockerDiff 설정 가이드

이 가이드는 **Rootless Podman** 환경을 기준으로 작성되었습니다.

### 1. Podman 설치

먼저 패키지 목록을 업데이트하고 Podman을 설치합니다.

```bash
sudo apt update
sudo apt install -y podman

```

### 2. Docker 명령어 링크 생성

`docker` 명령어를 입력했을 때 `podman`이 실행되도록 심볼릭 링크를 생성합니다.

```bash
sudo ln -s /usr/bin/podman /usr/bin/docker

```

### 3. DockerDiff 클론 및 환경 변수 설정

저장소를 클론하고, 어디서든 `ddiff`를 실행할 수 있도록 `PATH`를 추가합니다.

```bash
git clone https://github.com/junwha/DockerDiff
echo "export PATH=$(pwd)/DockerDiff:\$PATH" >> ~/.bashrc && source ~/.bashrc

```

### 4. Podman 전용 파일 준비

Podman 환경에서 필요한 전용 파일을 준비하고 실행 권한을 부여합니다.
(ddiff_podman, ddiff_podman.py 파일은 https://github.com/eikoda/DockerDiff_podman.git 에서 확인 가능)

```bash
# 파일 복사 후 권한 부여
chmod 777 ddiff_podman

# (대안) Podman 전용 브랜치를 직접 클론하는 경우
# git clone -b podman --single-branch --depth 1 https://github.com/eikoda/DockerDiff_podman.git

```

### 5. DockerDiff 서버 실행

`DockerDiff` 디렉토리로 이동하여 서버를 실행합니다.

```bash
cd DockerDiff/
./ddiff_podman server

```

### 6. 테스트용 컨테이너 실행 및 이미지 확인

정상적으로 작동하는지 확인하기 위해 예시 이미지를 실행하고 목록을 조회합니다.

```bash
# 컨테이너 실행 테스트
docker run --tls-verify=false -it ubuntu:22.04 /bin/bash

# 이미지 목록 확인
docker images

```

### 7. 이미지 비교 (Diff 수행)

두 이미지 간의 차이점을 분석합니다.

```bash
./ddiff_podman diff docker.io/library/ubuntu:22.04 localhost/ubuntu:vim

```

---

> [!NOTE]
> **Rootless Podman 안내**
> 본 설정은 **Rootless** 모드로 동작하므로 별도의 `sudo` 권한 없이 컨테이너를 관리할 수 있습니다.
> podman은 docker와 다르게 docker.io/library/ 또는 localhost/ 와 같은 prefix를 강제로 사용합니다.


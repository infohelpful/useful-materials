# 20,000개 테스트 더미 파일 생성 및 삭제 PowerShell 명령어

## 1. 더미 파일 20,000개 생성 명령어

### 64KB 파일 × 20,000개 생성 (총 약 1.25GB)
```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\Desktop\TestDummy" -Force; $data = New-Object byte[] 65536; 1..20000 | ForEach-Object { [System.IO.File]::WriteAllBytes("$env:USERPROFILE\Desktop\TestDummy\file_$_.dat", $data) }
```

### 10KB 파일 × 20,000개 생성 (총 약 195MB)
```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\Desktop\TestDummy" -Force; $data = New-Object byte[] 10240; 1..20000 | ForEach-Object { [System.IO.File]::WriteAllBytes("$env:USERPROFILE\Desktop\TestDummy\file_$_.dat", $data) }
```

### 생성 명령어 동작 설명
* `New-Item -ItemType Directory -Path "$env:USERPROFILE\Desktop\TestDummy" -Force` : 현재 로그인된 사용자의 바탕화면(`Desktop`) 경로에 `TestDummy` 폴더를 생성합니다. (`-Force`는 폴더가 이미 있어도 오류 없이 진행)
* `$data = New-Object byte[] 65536` : 메모리에 `65,536`바이트(64KB) 크기의 빈 데이터 배열을 한 번만 생성해 둡니다. (`10240`으로 바꾸면 10KB)
* `1..20000 | ForEach-Object { ... }` : 1부터 20,000까지 반복문을 실행합니다.
* `[System.IO.File]::WriteAllBytes("...\file_$_.dat", $data)` : 준비된 바이트 배열을 `file_1.dat` ~ `file_20000.dat` 파일로 디스크에 고속 기록합니다.

---

## 2. 더미 파일 20,000개 즉시 삭제 명령어

```powershell
Remove-Item -Path "$env:USERPROFILE\Desktop\TestDummy" -Recurse -Force
```

### 삭제 명령어 동작 설명
* `Remove-Item -Path "$env:USERPROFILE\Desktop\TestDummy"` : 지정한 `TestDummy` 폴더를 삭제 대상으로 지정합니다.
* `-Recurse` : 폴더 내부에 들어있는 하위 파일 20,000개를 모두 포함해 재귀적으로 삭제합니다.
* `-Force` : 삭제 확인 묻기 팝업이나 읽기 전용 속성 경고를 건너뛰고 즉시 영구 삭제합니다.
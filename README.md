# MFHunter

특정 드라이브(볼륨)의 파일 I/O 를 막고 있는 **MiniFilter 드라이버를 찾아 주는** 도구입니다.

[English](#english)

![MFHunter 진단 화면](Screenshots/MFHunter.png)

## 다운로드

[Releases](../../releases/latest) 에서 `MFHunter_vX.Y.Z.W.zip` 을 내려받아 **폴더에 압축을 푼 뒤** 실행합니다.

- 설치가 필요 없습니다.

## 실행 환경

- Windows 10 / 11 (64비트)
- **관리자 권한이 필요합니다.**

## 사용법

1. `MFHunter.exe` 를 실행합니다.
2. 드라이브 목록에서 진단할 드라이브의 번호를 입력합니다.
   - 목록에 없는 드라이브는 문자를 직접 입력합니다 (예: `X:`).
3. 결과는 `MFHunter.log` 에 저장됩니다.

## 결과 해석

| 결과 | 의미 |
|---|---|
| `모든 인덱스에서 Create 차단 없음` | 이 드라이브에서 Create 단계 차단이 감지되지 않았습니다 |
| `★ 차단 감지! 필터: <필터명>` | 해당 MiniFilter 가 차단자로 특정되었습니다. 리포트의 필터명·Altitude·제조사로 제품을 확인하십시오 |
| `★ 최상위 탐지에서 이미 차단됨` | 목록의 가장 위 필터 또는 그보다 위에서 막고 있습니다. 대개 EDR 류 보안 제품입니다 |
| 모든 인덱스에서 `아래에서 차단` | 목록의 가장 아래 필터보다 아래에서 막고 있거나, 파일 시스템 자체가 거부했습니다(읽기 전용 등) |
| `[주의] 로드 실패·비정상 결과 ...` | 일부 위치에서 진단하지 못했습니다. 한 번 더 실행해 주십시오 |

## 명령줄

관리자 권한 명령 프롬프트에서 실행합니다.

```
MFHunter.exe -t <드라이브|폴더>   진단 (예: MFHunter.exe -t X:)
MFHunter.exe -v <드라이브|폴더>   연결되어 있는 MiniFilter 목록만 출력
MFHunter.exe -u                  설치된 MFHunterDrv.sys 드라이버 제거 (기본적으로 자동 제거됨)
MFHunter.exe -h                  도움말
```

`-t` 와 대화형 진단의 종료 코드: `0` 차단 없음 · `1` 오류·중단 · `2` 차단 필터 특정 · `3` 차단은 있으나 필터를 하나로 특정하지 못함.

## 주의

- 진단 중 커널 드라이버를 설치·로드·제거하므로 일부 백신·EDR 제품이 경고하거나 막을 수 있습니다.

## 라이선스

개인·기업·기관 누구나 **무료로 사용**할 수 있습니다. 단, **재배포는 허용하지 않습니다.**
다른 사람과 공유할 때는 이 페이지의 링크를 알려 주십시오. 수정, 역설계, 판매는 금지되며 무보증으로 제공됩니다.
자세한 조건은 [LICENSE](LICENSE) 를 참고하십시오.

---

<a id="english"></a>

## English

A tool that **finds the MiniFilter driver blocking file I/O** on a specific drive (volume).
The user interface is in Korean.

### Download

Download `MFHunter_vX.Y.Z.W.zip` from [Releases](../../releases/latest), **extract it to a folder** and run it from there.

- No installation is needed.

### Requirements

- Windows 10 / 11 (64-bit)
- **Administrator rights are required.**

### Usage

1. Run `MFHunter.exe`.
2. Enter the number of the drive to diagnose from the drive list.
   - For a drive that is not listed, type its letter (e.g. `X:`).
3. The result is saved to `MFHunter.log`.

### Reading the result

| Result (in Korean) | Meaning |
|---|---|
| `모든 인덱스에서 Create 차단 없음` | No blocking was detected at the Create stage on this drive |
| `★ 차단 감지! 필터: <filter>` | That MiniFilter was identified as the blocker. Check the product by its filter name, altitude and vendor in the report |
| `★ 최상위 탐지에서 이미 차단됨` | Blocked at or above the topmost filter in the list, typically by an EDR-type security product |
| `아래에서 차단` at every index | Blocked below the lowest filter in the list, or rejected by the file system itself (e.g. read-only) |
| `[주의] 로드 실패·비정상 결과 ...` | Some positions could not be diagnosed. Please run it once more |

### Command line

Run from an elevated command prompt.

```
MFHunter.exe -t <drive|folder>   Diagnose (e.g. MFHunter.exe -t X:)
MFHunter.exe -v <drive|folder>   List the attached MiniFilters only
MFHunter.exe -u                  Remove the installed MFHunterDrv.sys driver (normally removed automatically)
MFHunter.exe -h                  Help
```

Exit codes for `-t` and interactive diagnosis: `0` no blocking · `1` error or aborted · `2` blocking filter identified ·
`3` blocking detected but not narrowed down to a single filter.

### Notes

- Because it installs, loads and removes a kernel driver during diagnosis, some antivirus or EDR products may warn about or block it.

### License

Free to use for anyone, including individuals, companies and organizations. **Redistribution is not permitted.**
To share it, please share a link to this page instead. Modification, reverse engineering and resale are prohibited,
and the software is provided without warranty. See [LICENSE](LICENSE) for the full terms.

---

Copyright (c) 2026, Innotena

# 파워프로군 포켓 8 NDS 한국어 패치 v1.0.3

배포일　2026-12-20\
대상　일본판 `AP8J` 리비전 0, 32 MiB

배포 ZIP에는 원본 ROM과 패치 완료 ROM이 들어 있지 않습니다. 정품에서 추출한 일본판 NDS ROM이 필요합니다. 아래 표의 SHA-256과 일치하는 원본에 적용하세요.

## 지원 원본

| 파일 | 크기(바이트) | MD5 | SHA-256 |
|---|---:|---|---|
| Power Pro Kun Pocket 8 (Japan).nds | 33,554,432 | d7d1d98309f84c10cc8a6c282d6d7c8f | aec3c87d20df93194871ab00c96039924d5068b9794936f80539a02374366fcb |

원본 SHA-1　`8dbd2336191c1ddeb653620efb2e58c965cc43eb`

## 패치 결과

| 파일 | 크기(바이트) | SHA-256 |
|---|---:|---|
| PowerProKunPocket8-KO-v1.0.3.nds | 33,554,432 | cf2ceca6896fe162a865a1b63fcabbca188b43a1cd0344c736a0d673ea2edd1d |

결과 SHA-1　`35270cdae44ed844d4de6bfbf861aaf159312d15`

## 배포 파일

| 파일 | 크기(바이트) | SHA-256 |
|---|---:|---|
| [PowerProKunPocket8-KO-v1.0.3.zip](PowerProKunPocket8-KO-v1.0.3.zip) | 2,153,640 | c2045705fc6fa4e61a87e50f8f5b99b2f7dd2440d0ef2d65955f36360868cb8c |
| [PowerProKunPocket8-KO-v1.0.3.bps](PowerProKunPocket8-KO-v1.0.3.bps) | 2,340,214 | 439bc9881fee0ed0456356b6df4fec336db42e5eae5a0ff7b545cd26c03fba73 |

ZIP에는 BPS 패치, 적용 스크립트(`apply_patch.py`, `bps.py`), 설명서(`README.txt`), 파일 정보(`manifest.json`)와 글꼴 라이선스가 들어 있습니다. 별도 BPS 파일은 ZIP 안의 패치와 같습니다. [SHA256SUMS.txt](SHA256SUMS.txt)로 배포 파일을 확인할 수 있습니다.

## 추가 기능 및 원작 오류 수정

- 선수 등록 시 빈칸을 찾는 처리, 이벤트·공부로 구속이 오를 때의 어깨 능력 반영, 쇼와편 투수의 초기 능력 설정을 수정했습니다.
- 사운드 모드에서 라디카세가 멈추는 현상과 관련된 처리도 수정했습니다. 플레이 중 해결 여부는 확인하지 못했습니다.

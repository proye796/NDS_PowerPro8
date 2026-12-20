# 파워프로군 포켓 8 NDS 한국어 패치 v1.0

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
| PowerProKunPocket8-KO-v1.0.nds | 33,554,432 | 93331efc1a44d7858fc6b6814868f6ec1ab12ac0a8252cf56fce9f049b5b4723 |

결과 SHA-1　`02fa068b8af3e79b145093690043d590d7f308eb`

## 배포 파일

| 파일 | 크기(바이트) | SHA-256 |
|---|---:|---|
| [PowerProKunPocket8-KO-v1.0.zip](PowerProKunPocket8-KO-v1.0.zip) | 2,151,559 | 39e0e3196493045bc4201eb1a5f0e58291b64b974af2dfe3167e3e5e3b7bf3ec |
| [PowerProKunPocket8-KO-v1.0.bps](PowerProKunPocket8-KO-v1.0.bps) | 2,338,110 | cc67452d439ec47c73e28443d1bf6f3cbe66bd7dcf5d421a38c4d054ae3f8323 |

ZIP에는 BPS 패치, 적용 스크립트(`apply_patch.py`, `bps.py`), 설명서(`README.txt`), 파일 정보(`manifest.json`)와 글꼴 라이선스가 들어 있습니다. 별도 BPS 파일은 ZIP 안의 패치와 같습니다. [SHA256SUMS.txt](SHA256SUMS.txt)로 배포 파일을 확인할 수 있습니다.

## 추가 기능 및 원작 오류 수정

- 한글 이름과 오리지널 변화구 이름을 자모 단위로 입력하고 지울 수 있습니다.
- 선수 등록 시 빈칸을 찾는 처리, 이벤트·공부로 구속이 오를 때의 어깨 능력 반영, 쇼와편 투수의 초기 능력 설정을 수정했습니다.
- 사운드 모드에서 라디카세가 멈추는 현상과 관련된 처리도 수정했습니다. 플레이 중 해결 여부는 확인하지 못했습니다.

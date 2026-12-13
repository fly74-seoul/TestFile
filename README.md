# TestFile

RTU 모뎀 HTTP Range OTA 시험용 파일

| 파일 | 내용 |
|---|---|
| `rtu/rtu_B0_5.1_8B76FAB8.otx` | OTX (HTTP Range 다운로드용, XOR+이스케이프, 헤더 512B + 62페이지) |
| `rtu/rtu_B0_5.1_8B76FAB8.ota` | 같은 이미지의 OTA 파일 (이미지 + 매니페스트 64B) |
| `rtu/rtu_A0_5.2_1B7A3565.otx` | 073 Release (hw A, type 0, ver 5.2) OTX, LMS 서명(개발 키 A) + AES-128-CTR 암호화 |
| `rtu/rtu_A0_5.2_1B7A3565_pages.txt` | 위 파일 페이지별 Range / CRC-32 |
| `rtu/rtu_A0_5.3_5A8611CC.otx` | 073 Release ver 5.3, LMS 서명(개발 키 A) + AES-128-CTR 암호화 |
| `rtu/rtu_A0_5.3_5A8611CC_pages.txt` | 위 파일 페이지별 Range / CRC-32 |
| `rtu/rtu_A0_5.4_A501E60C.otx` | 073 Release ver 5.4, LMS 서명(개발 키 A) + AES-128-CTR 암호화 |
| `rtu/rtu_A0_5.4_A501E60C_pages.txt` | 위 파일 페이지별 Range / CRC-32 |
| `rtu/rtu_A0_5.5_EB7D5D7A.otx` | 073 Release ver 5.5 (부트로더 진단 표시 포함), LMS 서명(개발 키 A) + AES-128-CTR 암호화 |
| `rtu/rtu_A0_5.5_EB7D5D7A_pages.txt` | 위 파일 페이지별 Range / CRC-32 |
| `rtu/rtu_A0_5.6_9982E502.otx` | 073 Release ver 5.6 (LCD 갱신 개선), LMS 서명(개발 키 A) + AES-128-CTR 암호화 |
| `rtu/rtu_A0_5.6_9982E502_pages.txt` | 위 파일 페이지별 Range / CRC-32 |
| `rtu/rtu_B0_5.1_8B76FAB8_pages.txt` | 페이지별 Range / 해독 길이 / CRC-32 (장비 시험 CLI 결과 비교용) |

- 이미지 : 083 Release (hw B, type 0, ver 5.1), A+B+C 적용 빌드
- 생성 : `Tools/ota_pack.py app.bin --ota ... --otx ...`

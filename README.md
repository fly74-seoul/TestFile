# TestFile

RTU 모뎀 HTTP Range OTA 시험용 파일

| 파일 | 내용 |
|---|---|
| `rtu/rtu_B0_5.1_8B76FAB8.otx` | OTX (HTTP Range 다운로드용, XOR+이스케이프, 헤더 512B + 62페이지) |
| `rtu/rtu_B0_5.1_8B76FAB8.ota` | 같은 이미지의 OTA 파일 (이미지 + 매니페스트 64B) |
| `rtu/rtu_B0_5.1_8B76FAB8_pages.txt` | 페이지별 Range / 해독 길이 / CRC-32 (장비 시험 CLI 결과 비교용) |

- 이미지 : 083 Release (hw B, type 0, ver 5.1), A+B+C 적용 빌드
- 생성 : `Tools/ota_pack.py app.bin --ota ... --otx ...`

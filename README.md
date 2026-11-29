# 로뎀 POS 배포판

> 카페·식당용 POS 앱 로뎀 POS의 설치 파일 배포 저장소 (Android 태블릿, Windows PC)

- 소스 코드는 이 저장소에 없음, 설치 파일만 [Releases](../../releases)에 첨부

## 주요 기능

- 메뉴·옵션 선택 주문, 현금·계좌이체·선불권 결제
- 블루투스·USB 영수증 프린터 출력 (Android), 프린터 스풀러·COM 포트 출력 (Windows)
- 주문 내역, 매출 집계, 주문 취소
- 선불권 충전·사용·환불
- 기기 내 저장 (SQLite), JSON 파일 백업·복원

## 설치

### 요구 사항

- Android 태블릿 (가로 화면 전용)
- Windows 10 이상 64비트 PC

### Android

1. [최신 릴리스](../../releases/latest)에서 `RodemPoS_<버전>.apk` 다운로드
2. 파일 열기 → "출처를 알 수 없는 앱" 설치 허용 → 설치
3. 기존 버전 위에 덮어 설치하면 데이터 유지

### Windows

1. [최신 릴리스](../../releases/latest)에서 `RodemPoS_Setup_<버전>.exe` 다운로드
2. 실행 → "Windows의 PC 보호" 창이 뜨면 "추가 정보" → "실행"
3. 데이터 위치: `%APPDATA%\com.rodem\rodem_pos\`

## 주의

- 테스트용 빌드 (정식 서명 아님)
- 업데이트 전 앱의 설정 → 백업으로 데이터 내보내기 권장

# GPS Bridge
독립 Android 앱 소스. Android Studio에서 폴더 열기 후 Build APK 또는 Gradle 8.9에서 `gradle assembleDebug`. GitHub Actions 빌드 설정 포함. Android SDK 35 필요.
송신기: 정확한 위치 허용, 핫스팟/Wi-Fi 연결, GPS 공유 시작. 수신기: 같은 네트워크, 개발자 옵션 > 모의 위치 앱 > GPS Bridge, QR 스캔 후 수신 시작. QR은 앱 데이터 삭제 전까지 유지. AES-GCM 키는 기기별 생성, QR에 포함되므로 외부 공유 금지. UDP 45921 브로드캐스트, 200ms 송신 시도. 실제 GNSS 갱신률은 기기에 따름. 네트워크가 브로드캐스트를 막거나 티맵이 모의 위치를 거부할 경우 동작하지 않을 수 있음. 송수신 기기 시계 동기화 필요. 앱 실행 상태에서 시작하며 부팅 자동 시작은 미구현. 실제 빌드/실기기 시험 미실시.

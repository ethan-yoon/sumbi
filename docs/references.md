# 참고 자료 모음

작성일: 2026-12-18. 제품 카탈로그([catalog.md](catalog.md))를 정리하면서 찾은 자료입니다. 각 항목의 메모는 원문을 요약한 것이니, 결정에 쓰기 전에 원문을 다시 확인하세요.

## 1. Galaxy SmartTag (입출수 확인 1차 원리 검증)

| 자료 | 메모 |
|---|---|
| [Samsung: Is SmartTag2 Water Resistant?](https://www.samsung.com/ae/support/mobile-devices/does-smarttag-2-support-water-resistance/) | IP67. 통제된 조건에서 민물 1 m, 30분까지. 다이빙에는 별도 내압 하우징 필요 |
| [Samsung: SmartTag2 사용 전 주의사항](https://www.samsung.com/ae/support/mobile-devices/precautions-for-using-the-galaxy-smart-tag-2/) | 바닷물·수영장 물 노출과 급격한 수압 변화를 피하라고 안내 |
| [Samsung US: Galaxy SmartTag2](https://www.samsung.com/us/mobile-accessories/galaxy-smarttag2-black-ei-t5600bbegus/) | 장애물 없을 때 블루투스 최대 약 120 m |
| [SamMobile: SmartTag 3 아이폰 지원](https://www.sammobile.com/news/galaxy-smarttag-3-works-android-iphone/) | SmartTag 3부터 iOS 지원. 이전 모델은 아이폰 불가 |
| [SamMobile: SmartTag 3 아이폰에서 빠지는 기능](https://www.sammobile.com/news/galaxy-smarttag-3-key-features-missing-on-iphone/) | 한국 2026-10-07 출시. Compass View, Ring Phone, Left Behind 알림은 갤럭시 전용 |
| [Digital Trends: SmartTag 3와 iPhone](https://www.digitaltrends.com/phones/samsungs-galaxy-smarttag-3-finally-gives-iphone-users-a-reason-to-take-notice/) | 아이폰에서는 위치 확인·공유·주변 검색만 가능 |
| [Notebookcheck: SmartTag 3 출시](https://www.notebookcheck.net/Samsung-Galaxy-SmartTag-3-debuts-with-a-new-design-support-for-iOS-and-better-tracking.1412358.0.html) | iOS 17 이상 지원 |
| [9to5Google: SmartTag 3](https://9to5google.com/2026/09/30/samsungs-galaxy-smarttag-3-works-with-iphones-but-not-android-find-hub/) | 아이폰은 태그를 찾을 수 있지만 찾기 네트워크에는 기여하지 않음 |
| [Gadget Hacks: SmartTag3 아이폰 지원의 한계](https://samsung.gadgethacks.com/news/samsung-galaxy-smarttag3-iphone-support-has-key-limits/) | 아이폰 단독 등록 가능 여부는 삼성이 밝히지 않음 |
| [Samsung 개발자 포럼: SmartTag 서드파티 API 문의](https://forum.developer.samsung.com/t/galaxy-smart-tag-geolocation-third-party-application-api/25781) | 공개 SDK/API를 찾는 질문만 있고 답 없음 |
| [SmartThings 커뮤니티: 내 앱에서 SmartTag 정보 읽기](https://community.smartthings.com/t/smarttag-get-info-with-my-android-app/294527) | 클라우드 API로 일부 정보만 확인 가능 |
| [Notebookcheck: uTag](https://www.notebookcheck.net/uTag-A-third-party-app-that-lets-Samsung-SmartTags-work-with-non-Galaxy-Android-devices.959282.0.html) | 비공식 서드파티 앱. 제품 기반으로 쓰기엔 불안정 |
| [Samsung Developers: SmartThings Find 호환 기기 개발](https://developer.samsung.com/codelab/smartthings/find-device.html) | 파트너십 프로그램: 기기 사양, Device SDK, 테스트 도구, 기술 지원 |
| [Privacy Analysis of Samsung's Crowd-Sourced Bluetooth Location Tracking (arXiv)](https://arxiv.org/abs/2210.14702) | SmartTag BLE 광고 구조와 추적 방지 분석 |

## 2. AIS 조난 비콘 (Nautilus LifeLine 등)

| 자료 | 메모 |
|---|---|
| [Scuba.com: Nautilus LifeLine Marine Rescue GPS](https://www.scuba.com/p-AQUNLMR/) | AIS 161.975 / 162.025 MHz, DSC 156.525 MHz, 수심 130 m(캡 닫음) |
| [B&H: Nautilus LifeLine Marine Rescue GPS](https://www.bhphotovideo.com/c/product/1552942-REG/nautilus_gps_001_life_line_marine_rescue_gps.html) | 34마일 이내 선박에 조난 신호, CR123A 배터리 |
| [Backscatter: Nautilus LifeLine](https://www.backscatter.com/Nautilus-Lifeline-Marine-Rescue-GPS) | MMSI·면허·등록 불필요, 양성 부력 |
| [DIVER: Nautilus LifeLine 리뷰](https://divernet.com/scuba-gear/personal-locator-device-nautilus-lifeline-marine-rescue-gps/) | GPS 위치와 MOB 메시지를 AIS 장착 선박에 전송 |
| [DIVER: LifeLine AIS 아이콘 표시](https://divernet.com/2020/10/02/nautilus-lifeline-gps-personal-locator-beacon/) | 보트 차트플로터에 번호가 붙은 아이콘으로 표시 |
| [Mike's Dive Store: LifeLine 사양](https://www.mikesdivestore.com/products/nautilus-lifeline-marine-rescue-gps) | AIS 1 W, DSC 0.5 W |
| [Ocean Signal MOB2 EU 형식 시험 인증서](https://oceansignal.com/wp-content/uploads/2026/01/MOB2-RED-Type-Examination-Cert.pdf) | 상용 MOB 기기의 인증 사례 |

## 3. AIS 송신 규정·표준 (자체 AIS 비콘 검토용)

| 자료 | 메모 |
|---|---|
| [ETSI EN 303 098](https://standards.globalspec.com/std/9992616/en-303-098) | AIS를 쓰는 저출력 해상 개인 위치 장치의 최소 요건 |
| [ETSI EN 303 098 V2.1.1 (PDF)](https://www.etsi.org/deliver/etsi_en/303000_303099/303098/02.01.01_60/en_303098v020101p.pdf) | 유럽 무선기기 지침 조화 표준 |
| [IEC 61097-14 (AIS-SART)](https://standards.iteh.ai/catalog/standards/iec/8bbf2f2b-76b0-4585-9189-41abe66e80b6/iec-61097-14-2010) | AIS-SART 성능 요건과 형식 승인 시험 |
| [47 CFR § 80.233](https://www.law.cornell.edu/cfr/text/47/80.233) | 미국: IEC 61097-14 충족, 해안경비대에 시험 보고서 제출 |
| [일본 총무성: 선박 무선설비 형식 승인](https://www.tele.soumu.go.jp/e/sys/equ/typetest/) | 선박 무선설비는 형식 승인 필요 |
| [개정된 IMO 요건을 만족하는 AIS-EPIRB 설계 연구 (한국항해항만학회지, 2024)](https://koreascience.kr/article/JAKO202421955947518.pdf) | AIS 칩셋으로 161.975/162.025 MHz, GMSK 변조 구현 검증 |
| [익수자 구조 설비 관련 연구 (해양환경안전학회지, 2024)](https://koreascience.kr/article/JAKO202423443251904.pdf) | 국내 MOB 논의: 433 MHz RFID, V-Pass, 900 MHz IoT |

## 4. AIS 수신 (숨비 레스큐, 보트 키트)

| 자료 | 메모 |
|---|---|
| [AIS-catcher (GitHub)](https://github.com/jvde-github/ais-catcher) | 오픈소스 AIS 수신기. NMEA를 UDP/HTTP/TCP로 출력. GPL |
| [AIS-catcher for Android (GitHub)](https://github.com/jvde-github/AIS-catcher-for-Android) | RTL-SDR을 안드로이드에 USB로 연결해 수신 |
| [dAISy AIS Receiver (Tindie)](https://www.tindie.com/products/astuder/daisy-ais-receiver/) | DIY용 소형 수신기. dAISy + ESP8266 Wi-Fi 사례 |
| [dAISy Portable AIS Receiver (Starpath)](https://store.starpath.com/products/daisy-portable-ais-receiver) | 약 75달러 |
| [RTL-SDR.com: AIS Share](https://www.rtl-sdr.com/tag/ais-share/) | 안드로이드 + RTL-SDR 수신 앱 사례 |
| [AIS Radar (App Store)](https://apps.apple.com/us/app/id425345530) | Wi-Fi로 AIS 데이터를 받는 앱 사례 |

## 5. LoRa·Meshtastic (숨비 비콘)

| 자료 | 메모 |
|---|---|
| [Meshtastic: LILYGO T-Beam](https://meshtastic.org/docs/hardware/devices/community-supported/lilygo/tbeam/) | GPS + LoRa + 18650 배터리 홀더 보드 |
| [Meshtastic: 지원 하드웨어](https://meshtastic.org/de/docs/hardware/devices) | 보드별 MCU, 무선, BT, GPS 비교 |
| [Meshtastic: 초기 설정](https://meshtastic.org/docs/getting-started/initial-config/) | 지역 설정, 파이썬 CLI |
| [Seeed Studio: Meshtastic 지역별 주파수](https://wiki.seeedstudio.com/meshtastic_kit_wio_tracker_1110/) | KR 920.0~923.0 MHz |

### LoRa 규정과 거리 (2026-12-18 추가)

| 자료 | 메모 |
|---|---|
| [국내 917~923.5 MHz 대역 LoRa 성능 분석 (KoreaScience, 2017)](https://www.koreascience.or.kr/article/JAKO201712835102601.pdf) | 국내 대역에서는 주파수 호핑, LBT, 듀티 사이클 중 하나를 써야 함 |
| [MultiTech: KR920 LoRa 모듈 (LBT)](https://multitech.com/product/programmable-rf-modules-kr920-mhz-korea/) | 한국용 LBT 지원 모듈 판매 사례 |
| [The Things Network 포럼: 한국 LBT](https://thethingsnetwork.org/forum/t/is-lbt-listen-before-talk-supported-by-the-things-gateway/4381/3) | 한국은 LBT가 필수라는 커뮤니티 설명 (공식 문서로 재확인 필요) |
| [과기정통부 고시: 신고하지 아니하고 개설할 수 있는 무선국용 무선기기](https://www.law.go.kr/LSW/flDownload.do?flSeq=161548805) | 비면허 무선기기 출력·조건의 공식 근거 |
| [KC 무선인증 설명 (엘리먼트코리아)](https://elementkorea.kr/?p=9094) | 판매용 무선기기의 적합성평가 개요 |

- 필리핀 기준 대역·출력·NTC 형식 승인은 [LoRa 링크 설계](lora-link.md) 3절, 바다 위 LoRa 거리 사례는 같은 문서 2절 참고.
- 다이버 → 보트 이론상 거리(전파 수평선): 손에 든 0.2 m → 보트 2 m 약 7.7 km, SMB 1.5 m → 보트 2.5 m 약 11.6 km. 실제는 파도·출력 제한으로 더 짧으니 현장 측정 필요.

## 6. 숨비 로그 하드웨어 (2026-12-18 추가)

### 압력 센서

| 자료 | 메모 |
|---|---|
| [Blue Robotics Bar30 (GitHub)](https://github.com/bluerobotics/bar30-pressure-sensor) | MS5837-30BA, 최대 30 bar(300 m), I2C, 수심 분해능 2 mm |
| [Blue Robotics Bar30 제품 페이지](https://bluerobotics.com/store/electronics/bar30-sensor-r1/) | 하우징 관통형. 3.3 V I2C, 5.5 V까지 전원 입력 |
| [Bar 센서 가이드](https://bluerobotics.com/?p=227172) | M10 관통 부품 형태로 하우징 뚜껑의 M10 구멍에 설치. 예제 코드의 밀도: 민물 997, 바닷물 1029 kg/m³ |
| [RobotShop: Bar30 PCB 버전](https://www.robotshop.com/products/bluerobotics-bar30-high-resolution-300m-depth-pressure-sensor-pcb) | 49.98달러 (판매처 기준) |
| [TE MS5837-30BA 데이터시트](https://www.farnell.com/datasheets/2917217.pdf) | 용도: 다이브 컴퓨터, 웨어러블. 변환 시간 약 0.6~4.54 ms |
| [TE MS5837-30BA 제품 페이지](https://www.te.com/usa-en/product-CAT-BLPS0017.html) | 온도 출력 내장 |

메모:
- 센서 면은 반드시 물에 닿아야 함. 밀폐 하우징 안에 넣으면 안쪽 공기 압력만 잼.
- 하우징 안에 기압 센서를 하나 더 넣으면 누수 감지에 쓸 수 있음 (BlueROV2도 내부 기압 센서 사용).
- 1초 기록: 경과 시간 2 B + 수심(cm) 2 B + 수온(0.1 °C) 2 B = 6 B/초, 1시간 약 21 KB. RAM에 모아 1분마다 플래시에 기록.

### 방수 하우징

| 자료 | 메모 |
|---|---|
| [Blue Robotics 방수 하우징](https://bluerobotics.com/store/watertight-enclosures/wte-vp/) | 완성품 61달러부터. 2인치 아크릴 100 mm 튜브: 내경 약 49.5 mm, 외경 58 mm, 75 g, 225 m 등급. 2인치 뚜껑은 M10 구멍 0/2/4개 |
| [Blue Robotics 방수 하우징 카테고리](https://bluerobotics.com/product-category/watertight-enclosures) | 튜브 25달러~, 뚜껑 16달러~ |
| [RobotShop: 2인치 아크릴 무구멍 뚜껑](https://www.robotshop.com/products/bluerobotics-cast-acrylic-end-cap-blank-no-holes-50-mm-2-inch-500m) | 16달러 |
| [RobotShop: 2인치 알루미늄 뚜껑 M10 구멍 4개](https://www.robotshop.com/products/bluerobotics-end-cap-50-mm-2-inch-aluminum-4x-m10-hole-1000m) | 38달러 |
| [BlueROV2](https://bluerobotics.com/store/rov/bluerov2/) | 방수 확인용 진공 테스트 펌프를 함께 제공 |
| [AQUROV 공식 스토어 (AliExpress)](https://aqurov.fr.aliexpress.com/store/1102884541) | ROVMAKER 아크릴 뚜껑 10.09달러, 아크릴 튜브 29.43달러, M10 관통 부품 12.75달러 등. 수심 등급 불확실 → 압력 시험 필수 |
| [AliExpress: M10 포팅 케이블 관통 부품](https://de.aliexpress.com/item/1005005842123428.html) | 부속품 구매처 사례 |
| [Blu-Sub 아크릴 튜브](https://blu-sub.com/products/subsea-enclosure-acrylic-tube) | 250 m 등급, M10 구멍. 지름 85 mm부터라 숨비 로그엔 큼 |

결론 메모: 시제품은 Blue Robotics 2인치(M10 구멍 뚜껑) + Bar30. 알리 부품을 모아도 비슷한 가격에 수심 등급이 불확실함. 펌웨어가 안정되면 에폭시 포팅으로 소형화.

### 다이브 컴퓨터 관련 (참고)

| 자료 | 메모 |
|---|---|
| [EN 13319:2000 (BSI)](https://knowledge.bsigroup.com/products/diving-accessories-depth-gauges-and-combined-depth-and-time-measuring-devices-functional-and-safety-requirements-test-methods) | 수심계, 수심·시간 측정 장치의 기능·안전 요건과 시험 방법 |
| [EN 13319 요약 (iTeh)](https://standards.iteh.ai/catalog/standards/cen/5d35e933-ca50-4d80-8c9d-631f5597b784/en-13319-2000) | 감압 정보 표시는 범위에서 제외 |
| [heinrichs weikamp hwOS 펌웨어](https://heinrichsweikamp.com/service_/firmware-hwos-ostc-2-ostc-cr) | 오픈소스 기반 다이브 컴퓨터(OSTC) 펌웨어 |
| [DiveIno (GitHub)](https://github.com/kornel-schrenk/DiveIno) | 아두이노 기반 DIY 다이브 컴퓨터 프로젝트 |
| [divec (GitHub)](https://github.com/wydaegheb/divec) | Bühlmann ZHL + Gradient Factor 개인 프로젝트 |
| [libdivecomputer](https://sourceforge.net/p/libdivecomputer/code) | 다이브 컴퓨터 로그를 읽는 오픈소스 라이브러리 |

## 7. 위치정보 규정 (웹 관제 서비스, 국내)

| 자료 | 메모 |
|---|---|
| [위치정보의 보호 및 이용 등에 관한 법률 (현행)](https://www.nepla.ai/law/위치정보의%20보호%20및%20이용%20등에%20관한%20법률) | 개인위치정보 정의, 위치기반서비스사업 |
| [찾기 쉬운 생활법령: 개인위치정보 수집 동의](https://www.easylaw.go.kr/CSA/template/hwp/csm/1702/2-1-2-1/parsed/content.view.html) | 수집 전 이용약관 명시와 동의 |
| [비즈한국: 위치정보법 개정](https://bizhankook.com/articles/4984.html) | 개인위치정보를 다루면 허가·신고 필요, 아니면 신고 의무 폐지 |

필리핀 현장 기준 규정(Data Privacy Act 등)은 [관제 서비스 설계](control-service.md)의 열린 질문을 참고하세요.

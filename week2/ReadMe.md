# GPS 기반 칼만 필터(Kalman Filter) 위치 추정 프로젝트

Arduino MEGA 2560과 GPS 모듈(`AT6668`)로부터 실시간 위도·경도·고도(LLA) 데이터를 수신하고, MATLAB에서 2D 등속 모델 기반 칼만 필터(Kalman Filter)를 적용하여 위치 추정 및 궤적 시각화를 수행하는 프로젝트입니다.

---

## 1. 폴더 및 파일 구조

```text
week2/
├── GPS_LLA/
│   └── GPS_LLA.ino                 # Arduino MEGA 2560용 GPS 데이터 수신 및 시리얼 출력 스케치
├── GPS_KalmanFilter_HW/
│   ├── main.m                      # 실시간 GPS 수신, 칼만 필터 계산 및 지도 시각화 메인 코드
│   └── campus.geojson              # 지도 시각화를 위한 캠퍼스 GeoJSON 데이터
├── 2021245090_오유덕_보고서.pdf      # 2주차 과제 결과 보고서
├── star.png                        # 별 모양 궤적 주행 결과 캡처 이미지
├── star_log.csv                    # 별 모양 궤적 주행 시 기록된 GPS 및 칼만 필터 로그 데이터
├── 정지상태_녹화.mp4               # 정지 상태 실시간 필터링 동작 녹화 영상 (약 30초)
└── README.md                       # 
```

---

## 2. 사전 준비 환경

### 하드웨어 연결 (Arduino MEGA 2560 ↔ GPS 모듈)
* GND ↔ 검정 선 (`GND`)
* 5V ↔ 빨강 선 (`5V`)
* TX1 (18번 핀) ↔ 노랑 선 (`RXD`)
* RX1 (19번 핀) ↔ 흰색 선 (`TXD`)

### 소프트웨어 요구사항
* Arduino IDE (2.x 이상)
* MATLAB

---

## 3. 코드 실행 방법 (Quick Start)

새 폴더에 저장소를 `clone`한 직후 아래 순서대로 실행합니다. (`campus.geojson` 등 상대 경로 파일 인식을 위해 반드시 `GPS_KalmanFilter_HW` 폴더로 이동 후 실행해야 합니다.)

### Step 1. 저장소 클론 및 프로젝트 폴더 이동
```bash
git clone [https://github.com/youwin9191/RobotAlgorithm-GPS-Localization-team14.git](https://github.com/youwin9191/RobotAlgorithm-GPS-Localization-team14.git)
```

### Step 2. 아두이노 스케치 업로드 (`GPS_LLA`)
아두이노 보드를 PC에 USB로 연결한 뒤 아래 방법 중 하나로 `GPS_LLA.ino`를 업로드합니다. (포트 번호 `COM4`는 연결된 PC 환경에 맞게 수정)

* 방법 A: 터미널(Arduino CLI)에서 바로 업로드
  ```bash
  cd RobotAlgorithm-GPS-Localization-team14/week2
  arduino-cli compile --fqbn arduino:avr:mega GPS_LLA
  arduino-cli upload -p COM4 --fqbn arduino:avr:mega GPS_LLA
  ```

* 방법 B: Arduino IDE에서 업로드
  1. `GPS_LLA/GPS_LLA.ino` 파일을 엽니다.
  2. 상단 메뉴에서 보드(`Arduino Mega or Mega 2560`) 및 포트(`COMx`)를 선택한 뒤 업로드(`→`)를 실행합니다.
  3. 업로드 완료 후 시리얼 모니터는 반드시 닫아둡니다 (MATLAB 시리얼 통신 충돌 방지).

### Step 3. MATLAB 칼만 필터 실행 (`GPS_KalmanFilter_HW`)
실행 전 `GPS_KalmanFilter_HW/main.m` 파일 상단(25번째 줄)의 `port` 변수를 현재 연결된 포트 번호(예: `'COM4'`)로 맞춘 뒤 실행합니다.

* 방법 A: 터미널(OS 셸)에서 바로 실행
  ```bash
  cd RobotAlgorithm-GPS-Localization-team14/week2/GPS_KalmanFilter_HW && matlab -r "main"
  ```

* 방법 B: MATLAB 명령 창(Command Window)에서 실행
  ```matlab
  cd RobotAlgorithm-GPS-Localization-team14/week2/GPS_KalmanFilter_HW
  main
  ```

---

## 4. 실행 결과 및 종료 방법

* 실시간 지도 시각화: 실행 시 `GPS Kalman Filter` 창이 열리며, 회색 선(원래 GPS), 파란 점(잡음 추가 센서 값), 빨간 선 및 원(칼만 필터 추정 위치 및 95% 신뢰 구간)이 실시간으로 출력됩니다.
* CSV 로그 저장: `GPS_KalmanFilter_HW/main.m` 상단의 `logFile` 변수를 `'star_log.csv'`로 설정하면 1초 주기로 측정 및 추정 좌표가 자동 기록됩니다.
* 안전 종료: 실행을 멈출 때는 MATLAB 강제 중지 대신 지도 창 우측 상단의 닫기(`X`) 버튼을 눌러야 시리얼 포트(`clear gps`)가 정상적으로 해제됩니다.

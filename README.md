# 임영수 | Electronics Engineering

회로 해석·설계, 임베디드 제어, 디지털 시스템을 학습하고 구현해 왔습니다. 코드와 실험 근거를 바탕으로 설계 판단과 문제 해결 과정을 기록합니다.

## 대표 프로젝트

### 1. BEEP-BEEP | AI 기반 보행자 후방 안전 보조 스마트 백팩

**1년간의 4인 졸업 프로젝트 · 2026.12.14 완료**  
후방 카메라로 접근 차량과 이륜차를 추적하고, 위험 대상의 방향을 Android 앱으로 알리는 시스템입니다. Raspberry Pi 5와 Hailo-8L에서 YOLOv8s 검출 결과를 처리했습니다.

- **본인 기여** · 작은 객체의 관측을 앞당기고, 박스 폭과 최근 0.5초의 크기 추세를 TTC 판단에 반영했습니다. 대표 위험 객체와 좌우 방향을 결정하고 야외 영상을 판독했습니다.
- **같은 입력으로 비교** · 8대 중 3대에서 첫 위험 판정이 0.106~0.405초 빨라졌고, 4대는 동일했습니다. 나머지 1대는 개선 후에만 위험으로 판정했습니다.
- **야외시험 8회** · 영상으로 확인한 접근 48건 중 47건에서 Pi가 위험 경고를 출력했습니다. **객체 단위 경고 재현율 97.92%**로, 앱 수신율이나 전체 정확도와는 구분합니다.

[프로젝트](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1) · [접근 판단 코드](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/candidates/20261203/approach_policy.py) · [시험 결과와 한계](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/validation.md) · [버전별 구현](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/versions.md)

### 2. S32K144 MCU 기반 교육용 차량 전장 시스템

주행 제어·조향·클러스터 표시를 하나의 MCU에서 연동하는 팀 프로젝트입니다.

- **구현:** Embedded C · ADC · FTM PWM · LPIT · FSM, 제어 10ms와 한 자리 표시 갱신 0.05ms의 타이머 채널 분리
- **본인 기여:** 클러스터·연료 경고등 직접 구현, 가속 제어 로직 개발과 시스템 통합 참여
- **설계·검증:** 기능별 LPIT 채널 분리, 공유 변수 통합 및 실물 보드 D/R 클러스터 표시·모터 변수 연동 확인. 개인 최종 보고서의 표시 주기 0.5ms→2ms 조정 이력과 공개 코드 설정을 구분

공개 코드에는 제어 약 10ms·표시 약 0.05ms의 명목 설정이 있으며, 실물 시험 당시 펌웨어의 2ms 표시 조정 기록과는 버전 동일성이 확인되지 않았습니다. 시험 이력과 공개 소스의 잔여 검토 사항을 분리해 기록했습니다.

[저장소](https://github.com/YeongSu-Lim/Microprocess-Design) · [클러스터 코드](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/seven_segment.c) · [가속·경고등 코드](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/motor.c) · [아키텍처·핀맵·FSM](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/docs/architecture.md) · [구현과 기여](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/docs/implementation.md) · [실물 보드 검증 이력](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/docs/board-validation-evidence.md) · [공개 코드 검증 범위](https://github.com/YeongSu-Lim/Microprocess-Design/blob/main/docs/validation.md)

### 3. Verilog 기반 Single-Cycle MIPS CPU

32비트 데이터 경로와 명령어 제어 구조를 구현한 논리회로설계 프로젝트입니다.

- **구현:** ALU·레지스터 파일·메모리·PC·제어부 연결, HI/LO 연산과 CP0 외부 예외 처리 경로
- **기술 경험:** 명령어 인출부터 연산·메모리 접근·기록까지 RTL 구조 분석. 세부 모듈별 개인 담당 범위는 보완 예정
- **검증 결과:** 원본 통합 시뮬레이션에서 syscall에 따른 Halt 및 전체 1,646사이클 확인. R/I/J 분류 카운터 575/1,032/39의 합계도 일치. 원본 테스트벤치·명령어 파일은 저장소에 없어 재현 조건을 별도로 정리

[저장소와 기술 설명](https://github.com/YeongSu-Lim/Logic-Circuit-Design) · [데이터 경로 통합 RTL](https://github.com/YeongSu-Lim/Logic-Circuit-Design/blob/main/TOP.v) · [원본 시뮬레이션 검증](https://github.com/YeongSu-Lim/Logic-Circuit-Design/blob/main/docs/simulation-evidence.md) · [재현 계획](https://github.com/YeongSu-Lim/Logic-Circuit-Design/blob/main/docs/verification-plan.md)

## 기술 경험

| 분야 | 경험 |
| --- | --- |
| 회로 해석·설계 | GPDK045 BGR의 PVT Corner·Headroom·PSRR 분석, OrCAD PSpice 회로 시뮬레이션 |
| 임베디드·제어 | C, S32K144, GPIO ISR, ADC, FTM PWM, LPIT, FSM, 기능 통합 |
| 디지털·반도체 기초 | Verilog 데이터 경로·제어 로직, MOS 소자 동작점과 공정 Corner 검토 |
| 실환경 데이터 분석 | Python, 객체 크기 기반 TTC, 이동평균·시간적 조건, 반복 야외 검증 |
| 회로 실험 | 전자공학실험 수업에서 오실로스코프 측정·보고서 작성 |

팀 전체 구현과 개인 기여, 코드 분석과 실제 측정 결과를 구분해 기록합니다.

## 학술 활동

2026년 한국정보기술학회 하계종합학술대회 대학생 논문경진대회 **우수논문상(동상)** · 논문 **제1저자**  
「AI 기반 보행자 후방 안전 보조 스마트 백팩 개발」 — 공개 증빙 및 시험 근거는 [검증 문서](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/validation.md)에 구분합니다.

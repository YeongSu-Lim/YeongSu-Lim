# 임영수 | Electronics Engineering

회로 해석·설계, 임베디드 제어, 디지털 시스템을 학습하고 구현해 왔습니다. 코드와 실험 근거를 바탕으로 설계 판단과 문제 해결 과정을 기록합니다.

## 대표 프로젝트

### 1. AI 기반 보행자 후방 안전 보조 스마트 백팩

후방 영상의 객체 탐지·추적과 TTC(Time-To-Collision) 추정으로 보행자의 접근 위험 인식을 보조하는 팀 프로젝트입니다.

- **구현:** Raspberry Pi 5 · Hailo · Python, Bounding Box 기반 TTC, 이동평균과 시간적 위험 판단
- **본인 기여:** 접근 판단 알고리즘 개선·반복 야외 검증·논문 제1저자. 카메라 흔들림과 객체 자세 변화의 영향을 분석해 판단 기준 개선
- **결과:** 과거 자체 시험에서 통제 영상 약 95% → 보행 환경 50% 이하 → 개선 후 야외 약 85%. 현재 코드·후속 버전의 성능 수치와는 구분

[저장소](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1) · [알고리즘과 문제 해결](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/algorithm.md) · [버전별 구현](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/versions.md) · [검증 근거와 과제](https://github.com/YeongSu-Lim/Electronics-Engineering-Capstone-Design-1/blob/main/docs/validation.md)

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

### 4. 16비트 Ladner–Fischer 가산기 | 디지털 집적회로 설계

GPDK 45 nm에서 RCA16과 Ladner–Fischer 가산기(LF16)의 회로도를 설계하고, LF16은 레이아웃까지 구현했습니다. 같은 입력 패턴과 조건(0.9 V, 125 °C)에서 Spectre로 캐리 전달 방식에 따른 지연을 비교했습니다.

- **회로도 비교:** 관측된 최대 지연은 RCA16의 2.430 ns(`cout`)에서 LF16의 0.774 ns(`sum16`)로 68.16% 줄었습니다.
- **배선 후 분석:** 기생성분을 반영한 LF16에서는 최대 지연이 1.310 ns로 늘고 가장 늦은 출력이 `sum14`로 바뀌었습니다. 추출 파형에서 그룹 캐리 `C13`이 늦게 도착해 `sum14`의 하강 시점을 결정하는 것을 확인했습니다.
- **물리 검증:** 최종 레이아웃 면적 4,536.98 µm²(VDD 링 외곽 기준). PVS DRC 562개 규칙에서 위반 0건, LVS 일치. 지연은 해당 테스트벤치의 시뮬레이션 결과입니다.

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

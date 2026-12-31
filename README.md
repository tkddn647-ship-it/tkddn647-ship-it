<p align="center">
  <img src="./assets/header.svg" width="100%" alt="권상우 · Sangwoo Kwon — 센서와 주행 데이터를 다시 재서 원인을 찾고, 그 과정을 AI로 자동화하는 엔지니어"/>
</p>

<p align="center">
  <b>아주대학교 기계공학과</b> · 소프트웨어및컴퓨터공학 부전공 · 2027.08 졸업예정
</p>

<p align="center">
  <a href="https://tkddn647-ship-it.github.io"><img src="https://img.shields.io/badge/Portfolio-tkddn647--ship--it.github.io-38d9c0?style=for-the-badge&labelColor=0a0c0f" alt="포트폴리오 사이트"/></a>
  <a href="mailto:tkddn7099@naver.com"><img src="https://img.shields.io/badge/Email-tkddn7099%40naver.com-e9edf1?style=for-the-badge&labelColor=0a0c0f" alt="이메일"/></a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,pytorch,ros,linux,raspberrypi,arduino,fastapi,sqlite,githubactions,matlab&theme=dark" alt="Python, C++, C, PyTorch, ROS, Linux, Raspberry Pi, Arduino, FastAPI, SQLite, GitHub Actions, MATLAB"/>
</p>

<br/>

### 👋 About

- 로켓, 전기 경주차, 자율주행 레이싱카, 수중 로봇을 팀으로 만들며 기구 설계부터 펌웨어, ROS 2, 강화학습까지 다뤘습니다.
- 요즘은 주행 기록과 공공데이터를 점검하는 일을 AI 도구로 자동화합니다. AI가 낸 결과는 다시 계산해서 씁니다.
- **Now** · 무브와이즈랩 연구개발팀 인턴 연구원 · 현장실습에서 LLM과 로컬 AI를 다루는 중

<br/>

### 📌 Highlights

| | | |
|:-:|:-:|:-:|
| **5.0 → 6.0 m/s**<br/><sub>자율주행 레이싱카 지도 압축 해결<br/>학교 최초 출전 대회 본선</sub> | **오차 3.4%**<br/><sub>차량 계측 최고속도<br/>섀시 다이나모와 비교</sub> | **0 → 99.5%**<br/><sub>주행 로그 연속 이상값 탐지율<br/>결함 주입 시험</sub> |
| **상위 10%**<br/><sub>AX인재전쟁 2,916명 중<br/>삼일PwC 과제 · 개인</sub> | **대상**<br/><sub>전국대학교로켓발사대회<br/>한국항공우주연구원장상 · 팀</sub> | **제1저자 2편**<br/><sub>한국도로학회 학술대회<br/>실외이동로봇 정지거리</sub> |

<br/>

### 🔧 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

**🏁 [ROBORACER 실차 주행 스택](https://github.com/tkddn647-ship-it/f1tenth_ajou)**<br/>
<sub>ROS 2 · SLAM · 팀</sub>

Jetson 위에 센서 → 위치추정 → 추종 → 비상 제동까지. 직선에서 찌그러지던 지도를 스캔 매칭 범위 조정으로 고쳐 **5.0 → 6.0 m/s**, 본선 진출.

`ROS 2` `Cartographer` `C++` `Jetson`

</td>
<td width="50%" valign="top">

**🏎️ [지도 없이 달리는 레이싱카 강화학습](https://github.com/tkddn647-ship-it/2027_F1tenth_test)**<br/>
<sub>RL · Sim-to-Real · 개인</sub>

라이다·IMU·바퀴속도만 보고 조향과 속도를 내는 SAC. 12월에는 팀 차량 실측값으로 시뮬레이터 **simapp**을 다시 만들어 5.6 m/s 제동 거리 **6.48 m ↔ 실측 6.5 m**를 맞추고, 조향 지연을 보상하는 예측 스캔을 실험 중.

`PyTorch` `SB3` `numpy` `ROS 2`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📊 [주행 로그 SQL 품질 검증](https://github.com/tkddn647-ship-it/afa-telemetry-sql)**<br/>
<sub>SQL · Data Quality · 개인</sub>

실주행 198,027행을 SQLite로 옮겨 품질 검사부터 보고서까지. 결함 주입 시험으로 빈틈을 찾아 연속 이상값 탐지 **0 → 99.5%**, AI가 짠 SQL은 채점해 **16/17**.

`SQLite` `pandas` `GitHub Actions` `MCP`

</td>
<td width="50%" valign="top">

**⚡ [전기 경주차 계측 시스템](https://github.com/tkddn647-ship-it/afa2026)**<br/>
<sub>Formula Student · Embedded · 계측 파트장</sub>

STM32에서 센서·CAN을 한 타임라인으로 모아 서버 대시보드까지. 수집 주기 **10 → 100 Hz**, 다이나모 대비 오차 **3.4%**, 사후 검증으로 누락 원인 추적.

`C` `STM32` `CAN` `Raspberry Pi` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🧴 [품질 이슈·회수·재공급 시스템](https://github.com/tkddn647-ship-it/w03-quality-recall)**<br/>
<sub>AX인재전쟁 · 상위 10%</sub>

회수 판정은 규칙 엔진, 문장은 AI, 의결은 사람. 숫자가 계산값과 다르면 AI 문장을 다시 만들고, 자동 테스트 **195개**.

`FastAPI` `Pydantic` `Gemini API` `pytest`

</td>
<td width="50%" valign="top">

**🤖 [AI Office](https://github.com/tkddn647-ship-it/ai-office)**<br/>
<sub>LLM Automation · 개인</sub>

이슈에 라벨 하나로 계획 → 구현 → 검토 → PR. 자동 병합 없이 사람이 확인, 실제 레포 2곳에서 PR **24개 모두 병합**.

`GitHub Actions` `Claude Code` `Cursor`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🏟️ [공공데이터 점검과 스포츠강좌 찾기](https://github.com/tkddn647-ship-it/kspo-opendata-check)**<br/>
<sub>공공데이터 활용 경진대회 출품 · 개인</sub>

한 기관의 개방 데이터 **58종**을 같은 규칙으로 점검해 목록 파일에서 빠진 **17종**을 찾고, 강좌 2,303개를 한 화면에서 검색.

`Python` `SQLite` `공공데이터 API`

</td>
<td width="50%" valign="top">

**🚀 [실측 추력으로 보정한 로켓 설계](https://github.com/tkddn647-ship-it/AJR-2_rocket)**<br/>
<sub>로켓 동아리 · 발사대회 대상 · 팀</sub>

로드셀로 추력을 직접 재서 시뮬레이션에 반영. 이상적인 곡선으로만 설계했다면 최고고도를 **18%** 과대평가했을 것이라는 계산.

`OpenRocket` `SolidWorks` `Genesis AI`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🥄 움직이는 머리를 따라가며 국을 흘리지 않는 식사 보조 로봇**<br/>
<sub>로봇프로그래밍 기말 프로젝트 · 2026-2 · 개인 · CoppeliaSim 시뮬</sub>

<img src="./assets/rp_spill_compare.jpg" width="100%" alt="왼쪽: 얼굴을 따라 기운 숟가락, 오른쪽: 수평을 유지한 숟가락"/>

깊이 점군을 트림 ICP(SVD)로 정합해 머리 6자유도 자세를 추적하고(입 오차 1.2 mm, 머리 20°), UR5 기구학·DLS 역기구학을 MATLAB에서 직접 구성. 얼굴 법선 추종이 손목 특이점에서 최대 1634°/s를 요구해 국을 쏟는 것을 찾고, 목표 필터·가속도 제한·숟가락 수평 유지로 머리 20°에서 남은 국 **58.2% → 97.3%**, 자세 성공 **3/8 → 8/8**.

`MATLAB` `CoppeliaSim` `ICP` `DLS IK` `Bullet`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🦺 대국민 K-water AI 경진대회 · 산업현장 사진 위험 판단 AI**<br/>
<sub>한국수자원공사 · 2026.11 ~ 12 · 개인 · Public 최고 53.61점, 20위 컷 약 75점 미달로 2단계 진출 못 함</sub>

<img src="./assets/kwater_scores.svg" width="100%" alt="제출본별 Public 점수"/>

사진 한 장에서 위험 유형 11종과 근거·예방수칙·조문을 JSON으로 내는 과제. 문장을 비운 진단 제출로 점수를 코드 F1과 문장 점수로 분해하고, 코드 정책을 바꿔 **48.84 → 53.61**. 제출 ZIP CRC 전수 검사로 손상 빌드 **7회를 모두 제출 전에 복구**, 8B 모델 int8 직접 양자화로 **17.5 → 8.8 GB**. 구현은 Claude·ChatGPT 활용.

`PyTorch` `Qwen3-VL` `LoRA · QLoRA` `SigLIP2` `DINOv2`

</td>
</tr>
</table>

<p align="center"><sub>장어로봇 제어, 바퀴 유체–구조 연성 해석, 논문, 활동 전체는 <a href="https://tkddn647-ship-it.github.io">포트폴리오 사이트</a>에 있습니다.</sub></p>

# ur-racestack-3d: UNICORN Racing 3D 스택 (ROS 1 Noetic)

[English](README.md) · **한국어**

ICRA 2026 제27회 RoboRacer 자율주행 대회 **1위** 스택(UNICORN Racing, HMCLab, UNIST). 3D 사전 지도 위 위치 추정, 3D 시간
최적 레이스라인, 경사를 고려한 속도 계획으로 경사와 다리가 있는 트랙을 달린다. 연구실 스택에서 가져왔다(`NOTICE.md`).

| 모듈 | 무엇 |
|---|---|
| 상태 추정 | GLIL(3D 지도 위 라이다·IMU 위치 추정) — 공개 저장소가 아니라 포함하지 않음 |
| 예측 | `prediction/gp_traj_predictor` |
| 전역 계획 | `planner/3d_gb_optimizer` = [ur-globalplan-3d](https://github.com/unicorn-racing/ur-globalplan-3d) (submodule) |
| 지역 계획 | `planner/fast_sqp_planner`, `spliner`, `recovery_spliner` |
| 상태 기계, 제어 | `state_machine`, `controller` |
| 도구 | `stack_master`(launch, 지도), rqt 플러그인, `f110_utils` |

ROS 1 센서 드라이버는 조직 드라이버 저장소의 `ros1` 브랜치에 있다(`sensors/README.md`). 설치는 `INSTALLATION.md`, 자세한 설명은
영어 [README](README.md). ROS 2 Rust 스택은 [ur-racestack](https://github.com/unicorn-racing/ur-racestack).

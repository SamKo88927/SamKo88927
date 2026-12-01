# Sam Ko

Senior Software Engineer in Taipei. I build production AI infrastructure: enterprise AI agent platforms, speech and
meeting-intelligence pipelines, and the multi-tenant APIs and billing behind them.

**Now** · Senior engineer on GNTC, Dcard's enterprise AI product line. I own the meeting transcription stack end to
end, lead projects from design doc to rollout, and stay first-line on-call for what I ship.

**What I work on**
- **AI agent platforms**: agent runtime, tool calling, MCP connectors, streaming, time-to-first-token tuning.
- **Speech pipelines**: live and final transcription, speech detection with ONNX models on Kubernetes, resumable
  recording uploads.
- **Platform and billing**: multi-tenant APIs with OAuth, usage metering, Stripe billing and credit ledgers.
- **Reliability**: Postgres query planning, queues (BullMQ, Pub/Sub, SQS), Terraform, on-call and root-cause fixes.

**On the side** · Embodied AI on real hardware: modified RoArm-M3 robot arms, camera-based vision, MuJoCo
simulation and agent-native control.

## Featured

### [roarm-mcp](https://github.com/SamKo88927/roarm-mcp)

[![PyPI](https://img.shields.io/pypi/v/roarm-mcp)](https://pypi.org/project/roarm-mcp/)
[![CI](https://github.com/SamKo88927/roarm-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/SamKo88927/roarm-mcp/actions/workflows/ci.yml)

An MCP server that lets LLM agents drive a Waveshare RoArm-M3 robot arm. Every motion is planned and checked in
MuJoCo by a safety layer the agent cannot bypass; a refused command returns a reason code and the nearest safe pose,
so the model can correct itself. On PyPI (`uvx roarm-mcp`) and in the official MCP Registry.

<a href="https://github.com/SamKo88927/roarm-mcp"><img src="https://raw.githubusercontent.com/SamKo88927/roarm-mcp/main/docs/media/demo.gif" alt="roarm-mcp demo: a simulated RoArm-M3 moves to checked targets and refuses unsafe ones" width="560"></a>

### [mjguard](https://github.com/SamKo88927/mjguard)

[![PyPI](https://img.shields.io/pypi/v/mjguard)](https://pypi.org/project/mjguard/)
[![CI](https://github.com/SamKo88927/mjguard/actions/workflows/ci.yml/badge.svg)](https://github.com/SamKo88927/mjguard/actions/workflows/ci.yml)

The safety layer from roarm-mcp, generalised to **any MuJoCo-modelled arm**. Language models refuse unsafe requests
in chat but comply once they hold a robot's tools; mjguard puts the check below the model. A small TOML config names
the MJCF, joints and tool frame; every motion is planned and every waypoint checked against the robot's own model.
Ships 13 tested presets, from the LeRobot SO-ARM100 to the UR10e and Franka Panda (`uvx mjguard serve so_arm100`).

<a href="https://github.com/SamKo88927/mjguard"><img src="https://raw.githubusercontent.com/SamKo88927/mjguard/main/docs/media/demo.gif" alt="mjguard demo: a simulated Franka Panda refuses a move into the table and an out-of-reach move, then follows the suggested safe point" width="480"></a>

### [fdmguard](https://github.com/SamKo88927/fdmguard)

[![PyPI](https://img.shields.io/pypi/v/fdmguard)](https://pypi.org/project/fdmguard/)
[![CI](https://github.com/SamKo88927/fdmguard/actions/workflows/ci.yml/badge.svg)](https://github.com/SamKo88927/fdmguard/actions/workflows/ci.yml)

Function-first checks for 3D-printed parts, for agents and people who edit them: sweeps a part along its real
insertion path (straight, rotation or multi-leg) with FDM over-size, finds thin necks and strips, sizes printed holes,
screens bed stability, and compares every option against the unchanged original before ranking print metrics.
CLI, Python library and MCP server (`uvx fdmguard serve`).

## Open-source contributions

- **[vLLM Semantic Router](https://github.com/vllm-project/semantic-router)** (Go) · routing preview now reports the
  model the live router actually uses when no decision matches, and stays empty when the config has no routing
  decisions, with tests and API docs ([#7660](https://github.com/vllm-project/semantic-router/pull/7660)); corrected
  config guidance in AGENTS.md ([#7598](https://github.com/vllm-project/semantic-router/pull/7598)).

## Research (simulation studies)

Two studies on making a low-cost servo arm reliable, each with a technical report, figures and reproducible code.
Both are simulation studies so far; hardware validation is the next step.

- **[armdoctor](https://github.com/SamKo88927/armdoctor)** · fault detection from a short self-test against a MuJoCo
  twin: says which joint and which fault (payload, encoder zero offset, friction, weak servo, backlash) and how large.
  At a 5% false-alarm rate on held-out runs, the fault type is right in 92-97% of detected faults.
  [Technical report](https://github.com/SamKo88927/armdoctor/blob/main/TECH_REPORT.md)
- **[arm-calib](https://github.com/SamKo88927/arm-calib)** · wrist-camera calibration and grasp-time re-localisation for
  a servo arm whose joint readings are only good to ~0.3°: re-localising on a printed board at grasp time brings the
  target error from ~7 mm to under 1 mm (p95).
  [Technical report](https://github.com/SamKo88927/arm-calib/blob/main/TECH_REPORT.md)

## Stack

TypeScript · Python · Node.js · Postgres · Redis · GCP · AWS · Kubernetes · Terraform · ONNX · MuJoCo

[LinkedIn](https://www.linkedin.com/in/samko-pfm/)

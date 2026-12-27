# AeroAgent AI — Autonomous Mission & Diagnostics Agent

Built for **AI Agent Hackathon 2026** by **Deven Natha Khistriya**.

## Problem Solved
Field operators in agriculture, emergency search-and-rescue, and infrastructure inspection have to manually juggle weather checks, sensor telemetry, anomaly detection, and safe landing verification. **AeroAgent AI** automates this entire workflow through a single goal-driven AI Agent.

## How the AI Agent Works (ReAct Loop)
1. **Goal Decomposition:** Takes a natural-language mission objective and plans a 4-stage execution pipeline.
2. **Autonomous Tool Calling:** Sequentially invokes structured mission tools:
   - `check_weather_wind()` — verifies wind speed, visibility, and flight clearance.
   - `tcs3200_optical_crop_scanner()` / `thermal_ir_1k_scanner()` / `thermal_lidar_inspector()` — runs domain-specific diagnostics.
   - `verify_landing_zone()` — checks optical surface color, slope, and 360° obstacle clearance.
3. **Live Tactical Radar:** Renders real-time flight waypoints, radar sweep, and telemetry updates on an HTML5 Canvas.
4. **Report Synthesis:** Generates a structured diagnostic report using the **Gemini API** (`gemini-3.5-flash-lite` / `gemini-2.5-flash-lite`) with automatic fallback to an onboard autonomous synthesizer so judges can test immediately without an API key.

## Live Demo
Open the GitHub Pages link directly on mobile or desktop, pick a preset mission (or type your own), and click **Deploy Autonomous AI Agent**.

# ADR-0004: Repository location and prototype separation

- **Status:** Accepted (2026-09-23).
- **Context:** The selected project directory was empty, while an earlier ESP32-CAM prototype existed in a separate sibling repository.
- **Decision:** Initialize the production-oriented firmware and desktop application in `Sorting_Camera/`. Keep the earlier prototype read-only as a behavioral reference, not as the source of truth.
- **Consequences:** The new repository has its own source tree and history. Useful hardware observations, such as pin mapping and XCLK behavior, are carried forward into engineering documentation and decision records.

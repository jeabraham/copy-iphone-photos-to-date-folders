# Potential Internal Codebase Simplifications

This document outlines potential architectural and code-level refactorings to simplify the **Photo Copier / Date Folders** codebase without changing its core behavior or functionality.

---

## Philosophy & Goals

The core mission of this application is simple:
> **Take media from a source (SD card, iPhone USB, or Companion App), copy it into date-organized folders (`YYYY/YYYY-MM-DD`), and ensure zero duplicate files.**

Over time, adding multi-source support, Mac app GUI bindings, and timezone immunity introduced minor internal complexity. The refactorings below aim to reduce boilerplate, eliminate redundant mapping layers, and improve maintainability.

---

## 1. Structural & Architecture Simplifications

### A. Consolidate Settings & Options Models
* **Current State:** Options exist in three parallel structures:
  1. CLI Flag Parser (`Options.parse` in `copy-iphone-photos.swift`)
  2. App Preferences (`ImportSettings` & `SourceOverrides` in `Models.swift`)
  3. Translator function (`ImportJob.importerOptions()`)
* **Proposed Simplification:** Make `Options` the foundational struct, and have `ImportSettings` wrap or extend `Options` directly. 
* **Impact:** Deletes ~50 lines of mapping logic and reduces risk of missing settings when adding new options in the future.

### B. Replace Global C-Style Output Hooks with an `ImportLogger`
* **Current State:** To communicate progress between the CLI engine and SwiftUI, global `nonisolated(unsafe) var importerOutputSink` and `importerErrorSink` variables are used.
* **Proposed Simplification:** Pass an `ImportContext` or `ImportLogger` protocol instance into `run()` calls.
* **Impact:** Eliminates global mutable state, improves thread safety, and simplifies unit testing.

### C. Encapsulate Legacy Key Resolution in `PhotoPlanner`
* **Current State:** `PhotoPlanner.init` parses and handles legacy key formats (`v0`, `v1`, `local-v1`, raw paths) inline inside the initialization loop.
* **Proposed Simplification:** Extract legacy key normalization into a dedicated helper (`normalizeLegacyKey(_:)`).
* **Impact:** Keeps the main planning and reservation loop clean and easy to audit.

---

## 2. Codebase Cleanup & Obsolete Script Removal

### A. Remove Superseded Legacy Shell Scripts
* **Current State:** The project root contains `copy-sd-photos.sh` and `import-trip.sh`.
* **Proposed Simplification:** Remove or archive these scripts, as memory cards are now natively supported in `copy-iphone-photos.swift` and the Mac app with full timezone offset protection and marker management.
* **Impact:** Keeps the root repository focused on active source files.

### B. Consolidate Media Extension Definitions
* **Current State:** `photoExtensions` and `videoExtensions` are defined in `Options` and referenced in `CardImporter`.
* **Proposed Simplification:** Centralize all file extension matching in `Options` or a shared `MediaTypes` helper.
* **Impact:** Ensures consistent media type handling across CLI and Mac app modes.

---

## 3. Summary of Simplification Candidates

| Area | Change | Effort | Benefit |
| :--- | :--- | :--- | :--- |
| **Models** | Merge `ImportSettings` & `Options` mapping | Low | Removes ~50 lines of translator boilerplate |
| **Output Hooks** | Replace global `importerOutputSink` with context object | Low | Improves thread safety & testability |
| **Legacy Files** | Archive `copy-sd-photos.sh` and `import-trip.sh` | Minimal | Clean root directory structure |
| **Key Resolution** | Extract legacy key parsing in `PhotoPlanner` | Low | Cleaner planning loop logic |

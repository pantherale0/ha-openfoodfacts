# Automated Release Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add automated Release Please versioning/releases and a validated integration ZIP asset.

**Architecture:** A `main`-branch workflow invokes Release Please with root package configuration. When a release is created, or a manual tag is provided, it checks out that tag, archives the integration directory, validates ZIP and version, then uploads the ZIP.

**Tech Stack:** GitHub Actions YAML, Release Please v4, JSON configuration, Python standard library, GitHub CLI.

**Spec:** `docs/superpowers/specs/2026-12-02-automated-release-workflow-design.md`

## Global Constraints

- Keep the initial integration version at `0.1.0`.
- Bootstrap SHA: `0114ff3415ab90bcc3ea35f7f9105ff7c1879396`.
- Package only `custom_components/open_food_facts` as `open_food_facts.zip`.
- Do not make an actual GitHub release or alter unrelated files.

## Review Focus

- Manual tag supplied: tag checkout and asset upload use that tag, not Release Please outputs.
- Tag/version mismatch: packaging fails before upload.
- Corrupt archive: packaging fails before upload.
- Release PR not merged/no tag: package and upload steps are skipped.
- ZIP root structure: archive contains the integration files directly, not an extra parent directory.

---

### Task 1: Release workflow and configuration

**Files:**
- Create: `.github/workflows/release.yml`
- Create: `release-please-config.json`
- Create: `.release-please-manifest.json`

- [x] Add workflow triggers, permissions, concurrency, Release Please action, tag checkout, ZIP archive/version validation, and release asset upload as specified in the design.
- [x] Configure the simple root package with `v` tags, initial version `0.1.0`, bootstrap SHA above, and manifest `$.version` extra-file update.
- [x] Validate YAML/JSON syntax, ensure the package path/archive name/version comparison are correct, and run any available workflow linter. Do not publish a release.

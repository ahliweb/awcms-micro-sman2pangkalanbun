# Changelog

Semua perubahan penting pada proyek ini didokumentasikan di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan proyek ini menganut [Semantic Versioning](https://semver.org/lang/id/) dengan skema tag `vX.Y.Z`.

## [Unreleased]

### Changed

- CI: service container PostgreSQL pada job `test` dan `test-smoke` dinaikkan dari `postgres:17` ke `postgres:18.7` (rilis keamanan PostgreSQL 18 terbaru, 2026-11-12). Hanya CI; container bersifat ephemeral sehingga tidak ada data yang perlu dimigrasikan.

## [v1.0.0] - 2026-08-22

### Added

- Baseline versioning ditetapkan untuk repo ini (selaras dengan versi `package.json` yang sudah ada).

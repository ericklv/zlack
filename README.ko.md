<p align="center">
  <img src="docs/og.png" width="640" alt="Zlack">
</p>

# Zlack

<img src="src-tauri/icons/128x128.png" width="64" align="right" alt="Zlack 아이콘">

<p align="center">
  <a href="https://github.com/ericklv/zlack/releases"><img alt="GitHub 릴리스" src="https://img.shields.io/github/v/release/ericklv/zlack?style=flat-square&color=4A154B"></a>
  <a href="https://github.com/ericklv/zlack/blob/main/LICENSE"><img alt="MIT 라이선스" src="https://img.shields.io/badge/license-MIT-2EB67D?style=flat-square"></a>
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-native%20core-E01E5A?style=flat-square&logo=rust&logoColor=white">
</p>

[![Release](https://img.shields.io/github/v/release/sanguneo/zlack?color=36C5F0)](https://github.com/sanguneo/zlack/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-ECB22E)](LICENSE)

[English](README.md)

## 설치

[GitHub Releases](https://github.com/ericklv/zlack/releases/latest)에서
운영체제에 맞는 최신 패키지를 내려받아 설치한 뒤 Slack 워크스페이스에
로그인하세요. Google과 SSO 로그인은 공식 Slack 앱처럼 기본 브라우저에서
이어지고, 브라우저에서 마치면 Zlack이 로그인합니다.

| 운영체제 | 파일 |
| --- | --- |
| Windows (x64) | `Zlack_<버전>_x64-setup.exe` 또는 `Zlack_<버전>_x64_en-US.msi` |
| macOS 10.13 이상 (Intel, Apple Silicon 모두) | `Zlack_<버전>_universal.dmg` |
| Linux (x86_64) | `Zlack_<버전>_amd64.deb`, `Zlack-<버전>-1.x86_64.rpm`, `Zlack_<버전>_amd64.AppImage` 중 하나 |

설치한 뒤에는 같은 릴리즈 페이지에서 업데이트를 알아서 확인해요.

## 할 수 있는 일

- 워크스페이스 여러 개에 로그인해서 각각 다른 창으로 쓸 수 있어요. 최근에 쓴 두 개만 올려 두고, 나머지는 다시 들어갈 때 새로 불러와요. `Ctrl+1`부터 `Ctrl+9`까지 눌러 오가요.
- 새 메시지를 운영체제 알림으로 보여 줘요. 윈도우와 macOS에서는 알림을 누르면 그 대화로 바로 가요.
- 시스템 트레이 아이콘에 안 읽은 메시지와 멘션 상태가 표시돼요. 창을 닫아도 앱이 꺼지지 않고 트레이로 숨어요.
- `slack://open?team=...`, `slack://channel?team=...&id=...` 같은 `slack://` 링크를 열어요.
- Google은 웹뷰 안에서 로그인을 막기 때문에, Google 로그인은 기본 브라우저에서 이어서 해요.
- 이미지나 첨부 파일을 저장하기 전에 한 번 물어보고, 다운로드 폴더에 있는 파일을 덮어쓰지 않아요.
- 창을 최대화해 뒀는지 기억해요.

## CSS 바꾸기

Zlack 실행 파일과 같은 폴더에 `zlack.css` 파일을 두세요. 시작할 때 Slack 화면에 그 CSS를 넣어 주니까 보이는 건 뭐든 원하는 대로 꾸밀 수 있어요.

## 직접 빌드하기

Node.js 18 이상, Rust, 그리고 운영체제별 [Tauri 준비물](https://tauri.app/start/prerequisites/)이 있어야 해요.

```sh
npm install
npm run tauri build
```

`pretauri` 훅은 각 Tauri 명령을 실행하기 전에 `package.json`의 버전을 Rust
및 Tauri 매니페스트에 동기화합니다.

### 배포 패키지 빌드

| 실행 환경 | 명령어                       | `dists/`에 복사되는 결과물 |
| --------- | ---------------------------- | -------------------------- |
| Windows   | `npm run build:dist:windows` | NSIS `.exe`, WiX `.msi`    |
| macOS     | `npm run build:dist:unix`    | `.dmg`, `.app`             |
| Linux     | `npm run build:dist:unix`    | `.deb`, `.AppImage`        |

### 프로젝트 구조

```text
src/
└── index.html              # 번들에 포함되는 대체 스플래시
src-tauri/
├── preload.js              # Slack과 Tauri를 연결하는 브리지
├── src/
│   ├── main.rs             # 앱 생명주기와 워크스페이스 제어
│   ├── icons.rs            # 런타임 및 안 읽음 배지 아이콘
│   ├── platform.rs         # 플랫폼별 알림·런타임 연동
│   └── security.rs         # URL 및 외부 링크 보안 경계
├── capabilities/         # remote IPC permissions for Slack windows
├── Cargo.toml
└── tauri.conf.json
scripts/
└── update-version.js       # 매니페스트 버전 동기화
```

## 기여

이슈와 목적이 분명한 풀 리퀘스트를 환영합니다. 동작 변경을 제안할 때는
대상 플랫폼과 현재 동작을 재현하는 절차를 함께 적어 주세요.

- [이슈 등록](https://github.com/ericklv/zlack/issues)
- [변경 이력](CHANGELOG.md)

## 라이선스

[MIT](LICENSE)예요. Zlack은 Slack Technologies와 관계가 없어요.

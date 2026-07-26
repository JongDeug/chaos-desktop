# Chaos 데스크톱

[카오스](https://jongdeug.duckdns.org/chaos/) 데스크톱 앱의 **배포 전용** 저장소입니다.
소스는 별도 저장소에 있고, 여기에는 릴리스 바이너리만 올라갑니다.

## 내려받기

[최신 릴리스](../../releases/latest)에서 받으세요.

| 파일 | 용도 |
|---|---|
| `stable-macos-arm64-Chaos.dmg` | macOS (Apple Silicon) 설치용 |
| `stable-macos-arm64-Chaos.app.tar.zst` | 앱이 자동 업데이트에 쓰는 아카이브 |
| `stable-macos-arm64-update.json` | 버전·해시 메타 |

Windows 빌드는 준비 중입니다.

## 설치 (macOS)

1. `.dmg` 를 열고 **Chaos** 를 응용 프로그램 폴더로 끌어다 놓습니다.
2. 첫 실행은 한 단계가 더 필요합니다 — 아직 코드 서명이 없어 macOS 가 실행을 막습니다.
   - 앱을 **우클릭 → 열기** 를 선택하거나,
   - 터미널에서: `xattr -dr com.apple.quarantine /Applications/Chaos.app`

한 번 열어 두면 이후로는 그냥 실행됩니다.

## 쓰는 법

앱은 실서버를 그대로 띄웁니다. 웹에서 하던 것이 전부 그대로 동작합니다.

- **빠른 기록** — 카오스가 앞에 있을 때 `⌘⇧Space` (앱 메뉴 `기록 > 빠른 기록`)
- **메뉴바 트레이** — 카오스가 뒤에 있을 때 트레이에서 "빠른 기록"
- 기록은 웹의 기록 모드와 같은 곳에 쌓입니다. `⌘P` 로 원자 승격까지 됩니다.

## 버전

`major.minor.hotfix.fix` 4자리를 씁니다.

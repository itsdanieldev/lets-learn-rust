# 러스트를 배워보자: 처음 배우는 Rust

Python을 조금 아는 사람이 Rust의 개념을 처음부터 차근차근 익히도록 쓴 한국어 교재입니다.

**읽기:** https://itsdanieldev.github.io/lets-learn-rust/

- 소유권, 빌림, 트레이트, 라이프타임, 클로저, 스마트 포인터, 동시성까지 개념 21장 + 실습 프로젝트 15장 + 부록 3개
- 장마다 개념 설명 → 핵심 정리 → 실습(코드 → 실제 실행 결과 → 해석) 순서
- 책에 실린 실행 결과와 컴파일 오류는 모두 **rustc 1.97.0, 에디션 2024**로 실제 컴파일하고 실행해서 얻은 것
- 실습 프로젝트
  - 기초(8부): 단어 빈도 분석기, 할 일 관리 CLI, 성적 데이터 분석기
  - 중급(9부): 미니 grep, HTTP 요청 CLI, 수식 계산기
  - 상급(10부): 멀티스레드 웹 서버, 미니 Redis 서버, 네트워크 패킷 분석기, 교재 검색 엔진
  - LLM 트랙(11부, 선택): 터미널 AI 채팅, 도구를 쓰는 AI 에이전트, MCP 서버, LLM 게이트웨이, 교재 Q&A 챗봇
- 1~31장은 표준 라이브러리만 사용. 11부만 ureq, serde, serde_json을 쓰고, 예제는 API 키 없이 가짜 API 서버로 확인한 결과를 실음
- 설치 안내는 Windows, macOS, Linux별로 나뉘어 있음 (실행 결과는 Linux에서 얻음)

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 완성된 교재 (파일 하나, GitHub Pages가 이 파일을 보여 줌) |
| `source/ch/*.html` | 장별 원고 |
| `source/shell.html` | 화면 디자인과 동작(검색, 목차, 화면 모드) |
| `source/build.py` | 원고의 모든 예제를 실제 cargo로 컴파일·실행해 결과를 채우고 `index.html`을 만드는 스크립트 |
| `source/cache/` | 예제 실행 결과 저장소 (같은 코드는 다시 실행하지 않음) |
| `source/SPEC.md`, `source/EDIT.md`, `source/PROJ.md` | 원고 작성 규칙, 편집 기준, 실습 프로젝트 장 규칙 |

## 다시 만들기

Rust(rustup)와 Python 3가 있으면 됩니다. 11부 예제를 새로 실행하려면 처음 한 번 인터넷에 연결된 상태에서 크레이트를 내려받아 두어야 합니다(빌드는 `--offline`으로 돌아감).

```sh
cd source
python3 build.py --check ch/30_ownership.html   # 한 장의 예제만 실행해 확인
python3 build.py                               # 전체 빌드 → source/out/rust-textbook.html
cp out/rust-textbook.html ../index.html
```

# 러스트를 배워보자: 처음 배우는 Rust

Python을 조금 아는 사람이 Rust의 개념을 처음부터 차근차근 익히도록 쓴 한국어 교재입니다.

**읽기:** https://itsdanieldev.github.io/lets-learn-rust/

- 소유권, 빌림, 트레이트, 라이프타임, 클로저, 스마트 포인터, 동시성까지 24장 + 부록 3개
- 장마다 개념 설명 → 핵심 정리 → 실습(코드 → 실제 실행 결과 → 해석) 순서
- 책에 실린 실행 결과와 컴파일 오류는 모두 **rustc 1.97.0, 에디션 2024**로 실제 컴파일하고 실행해서 얻은 것
- 마지막 8부는 단어 빈도 분석기, 할 일 관리 CLI, 성적 데이터 분석기를 단계별로 완성하는 실습 프로젝트
- 설치 안내는 Windows, macOS, Linux별로 나뉘어 있음 (실행 결과는 Linux에서 얻음)

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 완성된 교재 (파일 하나, GitHub Pages가 이 파일을 보여 줌) |
| `source/ch/*.html` | 장별 원고 |
| `source/shell.html` | 화면 디자인과 동작(검색, 목차, 화면 모드) |
| `source/build.py` | 원고의 모든 예제를 실제 cargo로 컴파일·실행해 결과를 채우고 `index.html`을 만드는 스크립트 |
| `source/cache/` | 예제 실행 결과 저장소 (같은 코드는 다시 실행하지 않음) |
| `source/SPEC.md`, `source/EDIT.md` | 원고 작성 규칙과 편집 기준 |

## 다시 만들기

Rust(rustup)와 Python 3가 있으면 됩니다.

```sh
cd source
python3 build.py --check ch/30_ownership.html   # 한 장의 예제만 실행해 확인
python3 build.py                               # 전체 빌드 → source/out/rust-textbook.html
cp out/rust-textbook.html ../index.html
```

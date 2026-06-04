# 사다리 게임 (Ladder Game)

미니멀 다크 테마의 한국식 사다리 게임 웹앱입니다.

## 데모 화면

| 인원 선택 | 이름·상품 입력 | 사다리 게임판 | 전체 결과 |
|:---------:|:-------------:|:------------:|:--------:|
| 2~24명 선택 | 이름/상품 입력 및 섞기 | 경로 애니메이션 | 결과 JPG 저장 |

## 기능

- **2~24명** 지원
- 이름·상품 **기본값 제공** (유승오, 최정은 등 24명 한국 이름)
- **섞기 버튼** — 플레이어 순서 랜덤 재배치
- 이름 또는 상품 클릭 시 **경로 애니메이션** (빨간 점 이동)
- **전체 결과 보기** — 모든 경로 한번에 확인
- **JPG 저장** — 결과 화면을 이미지 파일로 저장
- **반응형** — 모바일 / 태블릿 / PC 지원
- 캘리그래피 이미지 삽입 지원 (`enjoy.png`, `congrats.png`)

## 사용 방법

1. `index.html` 파일을 브라우저에서 열기
2. 인원 수 선택 (기본 5명)
3. 이름과 상품 입력 (비워두면 기본값 사용)
4. **사다리 시작** 클릭
5. 이름을 클릭해 경로 확인
6. **전체 결과 보기** 또는 **저장** 버튼 클릭

## 이미지 파일 (선택)

`index.html`과 같은 폴더에 아래 파일을 넣으면 자동으로 표시됩니다.

| 파일명 | 위치 | 내용 |
|--------|------|------|
| `enjoy.png` | 첫 화면 시작 버튼 위 | 즐거운 시간 캘리그래피 |
| `congrats.png` | 결과 화면 하단 | 축하합니다 캘리그래피 |

> 투명 배경 PNG 권장. 흰 배경 이미지는 [remove.bg](https://www.remove.bg)에서 배경 제거 후 사용.

## 기술 스택

- Vanilla HTML / CSS / JavaScript (빌드 도구 없음)
- [Pretendard](https://github.com/orioncactus/pretendard) 폰트
- [Lucide Icons](https://lucide.dev)

## 제작

©Produced by You Seungoh. yso21@naver.com  
[youtube.com/@pianocanvas](https://youtube.com/@pianocanvas) | Healing Cafe Music

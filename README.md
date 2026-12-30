# end-word-game

둘이서 끝말잇기. 한 기기에서 두 사람 또는 세 사람이 번갈아 단어를 입력하는 한국어 끝말잇기 웹 게임입니다.

플레이: https://minsungchu.github.io/end-word-game/

## 구성

- `index.html`: 게임 화면과 로직 (빌드 과정 없음)
- `words.json`: 판정용 명사 목록 (약 32만 개)

## 규칙

- 사전에 있는 명사만 인정, 두 글자 이상
- 이미 나온 단어는 다시 쓸 수 없음
- 두음법칙 허용 (력 → 역, 로 → 노, 녀 → 여)
- 제한 시간 안에 잇지 못하거나 이을 단어가 없으면 패배

승패 기록, 점수, 월간 랭킹, 캐릭터 이름은 브라우저(localStorage)에 기기별로 저장됩니다.

## 단어 목록 출처

`words.json`은 [acidsound/korean_wordlist](https://github.com/acidsound/korean_wordlist)(국립국어원 표준국어대사전 기반 목록)에서 명사를 추려 만들었습니다.

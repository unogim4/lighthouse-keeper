# 등대지기 (Lighthouse Keeper)
> **EN** — A browser arcade game: sweep a lighthouse beam over incoming ships to turn them away before they hit the island. Single HTML file, no install. Play: https://unogim4.github.io/lighthouse-keeper/

밤바다에서 등대 불빛을 비춰, 섬으로 다가오는 배들이 방향을 돌리게 하는 브라우저 아케이드 게임입니다.

**▶ 바로 플레이: https://unogim4.github.io/lighthouse-keeper/**

## 실행 방법

위 링크로 접속하거나, 저장소를 내려받아 `index.html` 파일을 브라우저로 열면 됩니다. 설치할 것은 없습니다.

## 조작

| 입력 | 동작 |
| --- | --- |
| 마우스 이동 / 터치 | 불빛 조준 |
| ← → 또는 A D | 불빛 회전 |

## 규칙

- 화면 가운데가 섬과 등대입니다. 배들이 사방에서 섬을 향해 다가옵니다.
- 배를 일정 시간 비추면 노란 링이 채워지고, 배가 방향을 돌려 떠납니다. 배의 불이 빨간색에서 초록색으로 바뀝니다.
- 배가 섬에 부딪히면 등불이 하나 꺼집니다. 등불 3개가 모두 꺼지면 게임이 끝납니다.

| 배 | 특징 | 점수 |
| --- | --- | --- |
| 작은 어선 | 빠르지만 짧게 비춰도 돌아감 (약 0.4초) | 1점 |
| 화물선 | 느리지만 오래 비춰야 돌아감 (약 1초) | 2점 |

섬 가까이까지 온 배를 돌려보내면 1점을 더 받습니다.

## 난이도 변화

- 시간이 지날수록 배가 더 빨라지고 더 자주 나타나며, 화물선 비율도 늘어납니다.
- 1분이 지나면 안개가 끼기 시작해 불빛이 닿는 거리가 점점 짧아집니다 (최대 38% 감소).

## 기술

- HTML, CSS, JavaScript만 사용한 단일 파일 (Canvas 2D)
- 효과음은 Web Audio API로 생성
- 최고 기록은 브라우저 `localStorage`에 저장
- `prefers-reduced-motion` 설정 시 파도와 화면 흔들림 효과를 줄임

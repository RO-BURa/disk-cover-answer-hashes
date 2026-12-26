# 같은 원 n개로 단위 원판 덮기: n = 37, 43, 49 정답 해시

작성일 2026-12-27 (KST). 계산과 문서 작성에 AI Assistant 를 사용함.

단위 원판 {|x| ≤ 1} 을 반지름이 같은 원 n개로 덮는 문제에서, n = 37, 43, 49 에 대해 우리가 찾은 배치의 반지름과
그 최소다항식을 해시로만 공개한다. 정답 자체(최소다항식, 반지름 값, 배치 좌표)와 코드는 싣지 않는다.
disk-covering benchmark (pikaaa345) 가 정답을 공개하지 않은 칸이어서, 그 벤치마크와 같은 방식을 따른다.
전역 최적성은 증명하지 않았다.

*English summary.* SHA-256 answer hashes for covering the unit disk by n = 37, 43, 49 equal disks (minimal polynomial of the
radius and the radius to 20 digits). The answers themselves are
withheld, as the disk-covering benchmark withholds its references for these cells. Optimality is not proved.

## 파일

- `results/answer_hashes.json`: n = 37, 43, 49 의 해시.

## 해시 규칙

벤치마크의 규약 diskcover-minpoly-v1 과 같다. 반지름 r 의 최소다항식을 원시 정수 계수(상수항부터, 최고차 계수 양수)로 쓰고,
r 을 소수 20자리로 반올림해 다음 JSON 한 줄(키 정렬, 공백 없음)을 만든 뒤 SHA-256 을 계산한다.

```
{"coefficients":[a0,a1,...,ad],"n":N,"protocol":"diskcover-minpoly-v1","radius":"0.xxxxxxxxxxxxxxxxxxxx"}
```

벤치마크의 `tools/diskcover_answer.py --n N --coefficients coeffs.json --radius R --expected-sha256 <해시>` 로 대조할 수 있다.

## 근거의 성격

고정밀 수치 계산에 근거한 결과이며 증명은 아니다. 공개된 기록이 없어 다른 배치와 비교하지 못했다.

## 출처

- disk-covering benchmark: https://github.com/pikaaa345/disk-covering-benchmark (문제 정의, 해시 규칙)

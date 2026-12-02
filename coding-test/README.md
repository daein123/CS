# 코딩테스트 풀이

알고리즘 개념은 [`../algorithm/`](../algorithm), 실제 문제 풀이는 이 폴더에 기록합니다.

## 구조

```
coding-test/
├── baekjoon/      # 백준
├── programmers/   # 프로그래머스
└── leetcode/      # LeetCode
```

플랫폼 아래는 폴더를 더 나누지 않습니다. 난이도와 유형은 파일 상단 주석으로 남기고, 필요하면 `grep`으로 찾습니다.

## 파일명 규칙

`{문제번호}-{영어-kebab-case-제목}.{확장자}`

- `baekjoon/1260-dfs-and-bfs.py`
- `programmers/42586-feature-development.py`
- `leetcode/0001-two-sum.py`

## 풀이 파일 상단 주석

```python
"""
문제: https://www.acmicpc.net/problem/1260
난이도: 실버 2
유형: 그래프, DFS, BFS
관련 개념: ../../algorithm/graph-traversal.md
풀이 일자: YYYY-MM-DD
결과: 성공 | 실패 후 해설 참고 | 재풀이

접근:
  - 핵심 아이디어를 2~3줄로

복잡도: 시간 O(V + E), 공간 O(V)

회고:
  - 막혔던 부분, 다음에 다르게 할 점
"""
```

## 커밋 메시지 규칙

개념 노트 기록과 섞이지 않도록 접두어를 구분합니다.

- 풀이: `solve: [BOJ 1260] DFS와 BFS`
  - 프로그래머스는 `[PGS 42626]`, LeetCode는 `[LC 2]`
- 개념 노트: `docs: TCP 3-way handshake 정리`

# [프로그래머스 84021] 퍼즐 조각 채우기

```
문제: https://school.programmers.co.kr/learn/courses/30/lessons/84021
난이도: Lv. 3
유형: 그래프 탐색(BFS), 구현, 시뮬레이션
관련 개념: ../../algorithm/ (BFS 노트 작성 시 링크)
풀이 일자: 2026-11-29
결과: 성공

접근:
  - game_board의 빈칸(0)과 table의 조각(1)을 각각 BFS로 덩어리째 뽑는다
  - 좌표에서 minRow, minCol을 빼 원점으로 옮기고 정렬해 "모양"만 남긴다
  - table 조각을 (r, c) -> (c, -r)로 최대 4번 돌려가며 빈칸 모양과 비교한다

복잡도: 시간 O(P² · k log k) (P = 조각 수, k = 조각 칸 수 ≤ 6), 공간 O(n²)

회고:
  - 회전은 좌표 공식 하나로 끝난다. 돌린 뒤 다시 원점 이동 + 정렬만 하면 된다
  - 라벨(loop:)과 break loop로 중첩 루프를 한 번에 빠져나올 수 있다
```

## 1. 문제 요약

- `n × n` 크기의 `game_board`(빈칸 0)와 `table`(조각 1)이 주어진다. (3 ≤ n ≤ 50)
- table의 조각을 **회전만** 해서(뒤집기 불가) game_board의 빈칸에 넣는다.
- 조각을 넣었을 때 **빈칸이 남거나 조각이 삐져나오면 안 된다.** 즉 빈칸 덩어리와 조각 모양이 정확히 같아야 한다.
- 최대한 많이 채웠을 때 채운 **칸의 총 개수**를 반환한다.
- 조각과 빈칸 하나의 크기는 1 ~ 6칸.

## 2. 풀이 흐름

1. 두 배열에 대해 각각 BFS로 조각(빈칸 덩어리)을 뽑아낸다.
2. 뽑아낸 조각마다 `minRow`, `minCol`을 찾아 모든 좌표에서 빼 준다. (원점 이동)
3. 2번으로 처리한 좌표 목록을 정렬한다. 같은 모양이면 같은 순서의 목록이 된다.
4. 조각을 90도 돌리는 것은 `(r, c) -> (c, -r)`과 같다는 점을 이용해, table 조각을 4방향으로 돌려 가며 빈칸과 비교한다.

```mermaid
flowchart TD
  A[game_board 빈칸 BFS] --> C[원점 이동 + 정렬]
  B[table 조각 BFS] --> D[원점 이동 + 정렬]
  C --> E{빈칸마다 table 조각 순회}
  D --> E
  E --> F{칸 수가 같은가}
  F -- 아니오 --> E
  F -- 예 --> G[90도 회전 → 원점 이동 → 정렬 → 비교, 최대 4번]
  G -- 일치 --> H[칸 수 누적, 조각 제거, 다음 빈칸으로]
  G -- 4번 모두 불일치 --> E
```

### 90도 회전 공식

`(r, c) -> (c, -r)`로 바꾸면 음수 좌표가 생기므로, 돌린 다음 **다시 원점 이동**을 해야 비교할 수 있다.

| 칸 | 원래 (ㄱ자) | 회전 직후 `(c, -r)` | 원점 이동 (열 +1) |
|---|---|---|---|
| A | (0, 0) | (0, 0) | (0, 1) |
| B | (0, 1) | (1, 0) | (1, 1) |
| C | (1, 1) | (1, -1) | (1, 0) |

```
원래          회전 후
■ ■           . ■
. ■           ■ ■
```

열 최솟값이 -1이라 모든 열에 1을 더했다. 이후 정렬하면 `(0,1) (1,0) (1,1)`이 되어 빈칸 쪽 목록과 순서대로 비교할 수 있다.

4번 돌리면 원래 모양으로 돌아오므로 회전은 최대 4번이면 모든 방향을 확인한다.

### 같은 모양 조각 중 아무거나 써도 되는 이유

이 풀이는 빈칸마다 **처음 맞는 조각**을 바로 쓴다(그리디). 이게 최적이 되는 이유는, 한 빈칸에 맞는 조각들은 전부 **같은 모양**이라 서로 바꿔 써도 결과가 똑같기 때문이다. 어떤 빈칸에 어떤 조각을 먼저 썼는지가 다른 모양의 빈칸에 영향을 주지 않는다. 그래서 "모양별로 빈칸 수와 조각 수 중 작은 쪽만큼 채운다"와 같은 결과가 나온다.

## 3. 최종 코드

```java
import java.util.*;
class Solution {
    public int solution(int[][] game_board, int[][] table) {
        ArrayList<ArrayList<int[]>> gList = normalize(bfs(game_board, 1));
        ArrayList<ArrayList<int[]>> tList = normalize(bfs(table, 0));

        sortArrayList(gList);
        sortArrayList(tList);

        int cnt = 0;

        for(ArrayList<int[]> glist: gList) {
            loop:
            for(ArrayList<int[]> tlist : tList) {
                if (tlist.size() != glist.size()) continue;

                boolean flag = true;
                ArrayList<int[]> compareList = new ArrayList<>(tlist);
                for(int i = 0; i<4; i++) {
                    flag = true;
                    compareList = doNormal(turnArrayList(compareList));
                    compareList.sort((a, b) -> {
                        if (a[0] != b[0]) return a[0] - b[0];
                        return a[1] - b[1];
                    });
                    for(int k = 0; k<compareList.size(); k++) {
                        int[] tArr = compareList.get(k);
                        int[] gArr = glist.get(k);

                        if(tArr[0] != gArr[0] || tArr[1] != gArr[1]) flag = false;
                    }
                    if (flag) {
                        cnt += tlist.size();
                        tList.remove(tlist);
                        break loop;
                    }
                }
            }
        }

        return cnt;
    }
    public ArrayList<int[]> turnArrayList(ArrayList<int[]> target) {
        ArrayList<int[]> retList = new ArrayList<>();

        for (int i = 0; i<target.size(); i++) {
            int[] arr = target.get(i);

            retList.add(new int[]{arr[1], -(arr[0])});
        }
        return retList;
    }
    public ArrayList<int[]> doNormal(ArrayList<int[]> target) {
        ArrayList<int[]> retList = new ArrayList<>();
        int[] arr = target.get(0);
        int minRow = arr[0];
        int minCol = arr[1];

        for(int i = 1; i<target.size(); i++) {
            int[] retArr = target.get(i);

            if (minRow > retArr[0]) minRow = retArr[0];
            if (minCol > retArr[1]) minCol = retArr[1];
        }

        for (int i = 0; i<target.size(); i++) {
            int[] ret = target.get(i);
            retList.add(new int[]{ret[0] - minRow, ret[1] - minCol});
        }

        return retList;
    }
    public ArrayList<ArrayList<int[]>> normalize(ArrayList<ArrayList<int[]>> target) {
        ArrayList<ArrayList<int[]>> retList = new ArrayList<>();

        for (ArrayList<int[]> list : target) {
            retList.add(doNormal(list));
        }

        return retList;
    }
    public void sortArrayList(ArrayList<ArrayList<int[]>> target) {
        for(ArrayList<int[]> list : target) {
            list.sort((a, b) -> {
                if (a[0] != b[0]) return a[0] - b[0];
                return a[1] - b[1];
            });
        }
    }
    public ArrayList<ArrayList<int[]>> bfs(int[][] target, int skip) {
        int[] dr = {-1, 1, 0, 0}; // 상, 하
        int[] dc = {0, 0, -1, 1}; // 좌, 우
        ArrayList<ArrayList<int[]>> result = new ArrayList<>();

        for(int i = 0; i<target.length; i++) {
            for (int j = 0; j<target[0].length; j++) {
                if(target[i][j] == skip) continue;

                ArrayList<int[]> list = new ArrayList<>();
                Queue<int[]> queue = new LinkedList<>();
                queue.add(new int[]{i, j});

                target[i][j] = skip;

                while(!queue.isEmpty()) {
                    int[] arr = queue.poll();
                    list.add(new int[]{arr[0], arr[1]});

                    for(int k = 0; k<4; k++) {
                        int newRow = arr[0] + dr[k];
                        int newCol = arr[1] + dc[k];

                        if ((newRow >=0 && newRow < target.length) && (newCol >= 0 && newCol < target[0].length)) {
                            if (target[newRow][newCol] == skip) continue;

                            queue.add(new int[]{newRow, newCol});
                            target[newRow][newCol] = skip;
                        }
                    }
                }

                if (list.size() == 0) continue;
                result.add(list);
            }
        }
        return result;
    }
}
```

- `bfs(board, skip)`: `skip` 값이 아닌 칸을 덩어리로 묶는다. game_board는 `skip = 1`(빈칸 0을 모음), table은 `skip = 0`(조각 1을 모음). 방문한 칸은 `skip` 값으로 덮어써서 방문 처리한다.
- `doNormal`: 한 조각의 원점 이동, `normalize`: 조각 목록 전체에 적용.
- `turnArrayList`: `(r, c) -> (c, -r)` 회전.
- `loop:` 라벨 + `break loop;`: 안쪽 회전 루프에서 바로 바깥 table 순회까지 빠져나와 다음 빈칸으로 넘어간다.

### 어려웠던 부분

1. `ArrayList`의 2단 중첩(`ArrayList<ArrayList<int[]>>`)으로 인해 구조가 복잡하다고 느껴졌다.
2. 조각을 돌리는 로직을 생각해 내기까지 시간이 다소 걸렸다.
3. 풀이에 필요한 코드 길이 자체가 길다.
4. 이미 game_board에 들어간 table 조각을 걸러내는 작업.

### 새로 배운 점

1. 조각을 90도 돌릴 때의 좌표 변화 `(r, c) -> (c, -r)`
2. Java의 `loop:` 라벨과 `break loop;` 문법

---

**약어 풀이**
- **BFS** (Breadth-First Search, 너비 우선 탐색): 시작점에서 가까운 칸부터 차례로 넓혀 가며 탐색하는 방법. 큐를 쓴다.
- **O(n²)** (Big-O 표기법): 입력 크기에 대한 실행 시간의 증가 정도. 여기서는 보드 한 변 n에 대해 n × n 칸을 본다는 뜻.
- **Lv.** (Level): 프로그래머스 난이도 단계.

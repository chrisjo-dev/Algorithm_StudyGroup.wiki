# Greedy ( 탐욕적 알고리즘 )
- 여러 경우 중 하나를 선택해야 할때마다 그 순간 최적이라고 생각되는 것을 선택해 나가는 알고리즘
- 한번의 선택이 다음 선택에는 전혀 무관한 값이여야 하며 매 순간의 최적해가 문제에 대한 최적해여야 한다는 의미이다
- 적용 예가 많지 않다. >> 보통 근사치 추정에 많이 쓰인다
- TSP와 NP-complete 문제를 풀기위해 많이 쓰임
## Minimum spanning tree 
- 그래프에서 사용. 
- 사이클 발생여부 : Union-Find 알고리즘 사용 > 사이클 테이블 만듬.
### Prim algorithm
- 임의의 정점에서 가중치가 가장 작은 간선을 선택, 선택된 정점과 연결된 간선들 중 가장 가중치가 작은 것들을 선택
- 시작정점을 MST집합에 포함 > 집합에 인접한 정점들 중 최소간선으로 연결된 정점 선택하여 MST에 추가 > N-1개 간선이 될 때까지 반복
 
시간복잡도는 주반복문이 정점의 수n만큼 반복하고, 내부 반복문이 n만큼 반복하므로 O(n^2)
### Krusckal algorithm
- 간선 선택을 기반으로함.
- 그래프의 모든 간선 중에서 가중치가 가장 작은 것부터 차례대로 선택한다 (cycle을 만드는 경우는 제외)ㅁ
- 시간복잡도는 O(nlogn)이다.
![크루스칼 그래프](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FIYeWM%2FbtqyMrEDmiw%2FYbdRMkXUyY0JCpf01jhi5K%2Fimg.png)
### 적용
- 그래프 내 적은 숫자의 간선만을 가지는 ‘희소 그래프’의 경우 Kruskal이 적합.<br/>
- 그래프에 간선이 많이 존재하는 ‘밀집 그래프’의 경우는 Prim이 적합.

## Dijkstra Algorithm
- 가중치가 있는 방향그래프에서 임의의 두 노드 사이의 최단거리를 구하는 알고리즘.
- 하나의 시작정점으로부터 모든 다른 정점까지의 최단 경로를 찾는 알고리즘이다.
- 하나의 시작정점으로부터 모든 다른 정점까지의 최단 경로를 찾는 알고리즘이다.
- 두개의 배열이 필요 > 방문한 노드 배열, 최단거리 갱신 배열
- 우선순위 큐 사용으로 속도를 높이는 방법이 있다.
- 시간복잡도는 O(N^2)
- 이게 왜 “욕심쟁이”인가?????
![다익스트라 그래프](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile21.uf.tistory.com%2Fimage%2F99DB9633598878032E524C)

## 거스름돈 나누기
```
# value는 내야하는 돈
def min_coin_count(value, coin_list):
    total_coin_count = 0
    details = list()
    coin_list.sort(reverse=True)
    
    for coin in coin_list:
        # 큰 단위의 코인으로 먼저 value를 나눔. 이 값은 갯수가 될 수 있음.
        coin_num = value // coin 
        
        # 모든 동전의 갯수를 알아야하기 때문에 담아준다.
        total_coin_count += coin_num
        
        # value값에 뺴줘서 단위와 갯수를 곱하면 이 값이 얼마를 뜻하는지 알 수있음.
        value -= coin_num * coin
        # coin은 단위, coin_num은 갯수
        details.append([coin, coin_num])
    return total_coin_count, details
```

## 용어정리

### 최소신장트리?
- 그래프내의 모든 정점을 포함하며 사이클을 포함하지 않는 트리 ( spanning tree ) 중 간선의 가중치의 합이 최소이며, N개 정점을 가지는 그래프에 반드시 N-1개의 간성이 사용된다. 통신, 도로망, 유통망에서 길이/구축비용/전송시간 등을 최소로 할 때 사용
### TSP?
- Traveling Salesman Problem, 외판원 문제
###  NP문제?
- https://namu.wiki/w/P-NP%20%EB%AC%B8%EC%A0%9C
- https://zeddios.tistory.com/92
- https://zeddios.tistory.com/93

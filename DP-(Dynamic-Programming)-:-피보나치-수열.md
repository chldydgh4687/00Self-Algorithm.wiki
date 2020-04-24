- ### 동적 계획법 (Dynamic Programming)  
#### 정의  
풀고자하는 문제가 반복되는 부분 문제들로 이루어져있을 때 사용하는 방법, 문제를 부분 문제로 나누고 부분문제의 답을 테이블에 저장하여 상위 부분 문제의 최적해를 구하는 방식이라 한다.

#### 분할 정복과의 차이
분할 정복의 대표적인 예는 Merge Sort, 이 경우 Top-Down 방식으로 전체 집합을 반으로 계속 나누어서 처리한다.
하지만 동적 계획법의 경우, 작은 문제부터시작해서 큰 문제를 해결하는 Bottom Up 방식이다. 하위의 결과에 의존하는 것이 특징이다.

``` 
ex) 피보나치 수열 : 수열의 n번째 위치에서 앞의 두 수를 더한 값이 위치하는 수열
(첫번째와 두번째는 0과 1이다.)
[1,1,2,3,5,8 ......]
```
```c
function fn (n) {
 if (n == 0) return 1;
 else if(n == 1) return 1;
 else return fn(n-1) + fn(n-2);
}
```
다음의 피보나치 코드를 재귀대로 늘여놓으면, 이런 식인데 fn(2)이 계산됬음에도 맨 아랫줄에서 한번 더 계산함을 볼 수 있다.
```c
fn(5);
fn(4) + fn(3);
fn(3)+fn(2)+fn(2)+fn(1)
fn(2)+fn(1)+fn(1)+fn(0)+fn(1)+fn(0)+fn(1)
```
동적 계획법은 fn(2), fn(3)의 결과를 안다면 반복 계산이 필요없지 않을까에서 메모리를 이용하여 알고리즘을 바꿔보자.
배열에 미리 기록된 답에 의해서 그 값을 가져오기때문에 위의 재귀는 다 하는 반면에 이와 같이 f(2), f(1)의 계산을 하지않을 수 있어서 알고리즘 복잡도를 줄일 수 있다.
  
![https://mblogthumb-phinf.pstatic.net/MjAxNzA4MDFfODEg/MDAxNTAxNTQ3NTUwMzIw._zERTm6ha2iFzOlg-RMyKxjuOnRrjX4xQFs-4bA79Wsg.Jki0jmXB4nt7cK0q_vUk0wqOjAIZS0bnZZmLQ9d-6FQg.PNG.cestlavie_01/Algorithms-F6CallTreeMemoized.PNG?type=w800](https://mblogthumb-phinf.pstatic.net/MjAxNzA4MDFfODEg/MDAxNTAxNTQ3NTUwMzIw._zERTm6ha2iFzOlg-RMyKxjuOnRrjX4xQFs-4bA79Wsg.Jki0jmXB4nt7cK0q_vUk0wqOjAIZS0bnZZmLQ9d-6FQg.PNG.cestlavie_01/Algorithms-F6CallTreeMemoized.PNG?type=w800)
```c
ulong fibonacci_with_dynamic(int n) {
	int i = 0;
	ulong result = 0;
	ulong* fibonacci_tbl = 0;
	if (n == 0 || n == 1) return n;
	
	fibonacci_tbl = (ulong*) malloc((n+1) * sizeof(ulong));
	fibonacci_tbl[0] = 0;
	fibonacci_tbl[1] = 1;
	for (i = 2; i <= n; i++) {
		fibonacci_tbl[i] = fibonacci_tbl[i - 1] + fibonacci_tbl[i - 2];
	}
	result = fibonacci_tbl[n];
	free(fibonacci_tbl);
	return result;
}
```
### [참고링크]  
[[#link1]](https://m.blog.naver.com/PostView.nhnblogId=cestlavie_01&logNo=221064226379&proxyReferer=https:%2F%2Fwww.google.com%2F)
[[#link2]](https://m.blog.naver.com/cestlavie_01/221064204796)
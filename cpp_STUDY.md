# Basic Syntax
### printf
```c++
using namespace std;
int main(){
  int value = 0;
  cout << value << "context"; //printf
  return 0;
}
```
### scanf
```c++
using namespace std;
int main(){
  int value = 0;
  cin >> value; //scanf
  return 0;
}
```
# STL  
:표준 C++ 라이브러리 (Standard Template Library)  
:프로그램에 필요한 자료구조와 알고리즘을 Template로 제공하는 라이브러리.  

---
### vector
- 동적할당 vector 1d

```c++
vector<int> value_name(size, data);
```
- 동적할당 vector 2d


```c++
vector< vector<int> > value_name(col_size);
for(i ; i < value_name.size(); i++) 
   value_name[i] = vector<int>(row_size,data); 
```
- value_name.push_back(value) : 인덱스 끝에 값 넣기
- value_name.size() : vector의 길이
- value_name.begin() : vector 시작 주소
- value_name.end() : vector 끝 

---
# String
- String s 로 선언
- s.at(위치) 문자열 s의 위치의 문자를 반환
- s.size(), s.length() 문자열 길이를 반환
- 객체끼리 파이썬처럼 문자열을 + 로 접합이 가능하다.
---

### #include <  algorithm  >

- sort(인덱스(시작),인덱스(끝))
```c++
//ex)
sort(value_name.begin(), value_name.end());
```
이런 식으로 부분정렬 또한 가능하다.
```c++
//a~b 범위의 부분정렬
sort(value_name.begin()+a, value_name.begin()+b);
```
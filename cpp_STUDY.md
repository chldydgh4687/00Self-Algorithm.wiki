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
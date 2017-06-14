## 1. 개요
`7개의 블록 프리셋을 배열로 미리 만든 후 Random을 이용하여 블록을 무작위로 생성하는 기능입니다.`

## 2. 적용 스크린샷

그냥 실행하시면 랜덤으로 블록이 떨어지는 것은 바로 볼 수 있기 때문에 따로 올리지 않겠습니다.

## 3. 코드 스크린샷
1. 블럭 프리셋

![](https://github.com/TripleHwang/Project-2/blob/master/Images/1_1.PNG)

2. 무작위 생성

![](https://github.com/TripleHwang/Project-2/blob/master/Images/1_2.PNG)

3. New Stone 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/1_3.PNG)

새로운 블럭을 생성하는 함수입니다. 먼저 next_stone에 다음에 나올 블럭 모양을 집어넣고, 블럭의 x,y좌표를 지정한 수 충돌체크를 해주고 만약 충돌한다면(생성시부터 충돌) 게임오버됩니다.
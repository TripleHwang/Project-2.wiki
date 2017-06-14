## 1. 개요
`한 줄이 모두 블럭으로 가득 차면 그 줄을 지우고 점수로 환산하는 기능입니다.`

## 2. 적용 스크린샷
테트리스에서는 당연하므로 따로 첨부하지 않았습니다.

## 3. 코드 스크린샷
1.Drop 함수에서의 부분

![](https://github.com/TripleHwang/Project-2/blob/master/Images/5_1.PNG)

가득 차있는 줄을 찾은 뒤 있다면 remove해준 후 점수를 얻는 함수를 불러옵니다.

2. Remove Row

![](https://github.com/TripleHwang/Project-2/blob/master/Images/5_2.PNG)

보드와 가득 찬 줄을 받아온 후 지운 다음 다시 합칩니다.

3. Add Cl Lines

![](https://github.com/TripleHwang/Project-2/blob/master/Images/5_3.PNG)

점수를 누계하고 레벨을 관리합니다.
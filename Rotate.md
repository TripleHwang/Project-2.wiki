## 1. 개요
`UP키를 누를 때마다 블럭을 시계 방향으로 회전시키는 기능입니다`

## 2. 적용 스크린샷
테트리스라면 당연한 것이기 때문에 따로 올리지 않겠습니다.

## 3. 코드 스크린샷

1. Rotate Stone 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/3_1.PNG)

Up키가 눌릴 때 불러지는 함수입니다. 새로운 인스턴스 객체를 만들어서 미리 시계방향으로 돌려줍니다. 그리고 충돌체크를 한 후 문제가 없다면 현재 블록에 아까 시계방향으로 돌린 인스턴스 객체를 추가합니다.

2. Rotate Clockwise

![](https://github.com/TripleHwang/Project-2/blob/master/Images/3_2.PNG)

블럭을 시계방향으로 회전시킵니다.
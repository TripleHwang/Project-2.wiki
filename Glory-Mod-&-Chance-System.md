## 1. 개요
`글로리 모드(쉬움 모드)와 찬스를 추가해주는 기능입니다.`

## 2. 적용 스크린샷

![](https://github.com/TripleHwang/Project-2/blob/master/Images/11_1.PNG)

이 곳에서 g를 선택하면 골라집니다.

![](https://github.com/TripleHwang/Project-2/blob/master/Images/12_1.PNG)

찬스가 3번 주어지는데 c로 찬스를 소비하면 10초간 같은 블럭이 나오게 됩니다.

## 3. 코드 스크린샷
1. Glorymode 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/12_2.PNG)

게임 시작 시 g를 누르면 start_state가 Glorymode를 뜻하는 3이 됩니다.

2. Chance & CancelChance 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/12_3.PNG)

c를 눌러 발동됩니다. 찬스를 사용했을 때 찬스 갯수를 하나 줄이고 10초 간 같은 블럭이 나오게 합니다. 10초 후 CancelChance로 종료합니다.
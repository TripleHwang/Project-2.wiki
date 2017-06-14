## 1. 개요
`게임 오버 조건을 충족하면 게임 오버됩니다. 그 후 다시 게임을 시작할 수 있습니다.`

## 2. 적용 스크린샷
![](https://github.com/TripleHwang/Project-2/blob/master/Images/11_1.PNG)

죽으면 게임 시작 화면으로 다시 되돌아온다.

## 3. 코드 스크린샷
1. new stone

![](https://github.com/TripleHwang/Project-2/blob/master/Images/11_2.PNG)

새로운 스톤이 생겨날 때 아래 있는 블록과 충돌한다면 게임 오버입니다. 게임 모드를 설정하는 start_state 를 0으로 gameover를 True로 만듭니다. 그 후 Run에서 조건문으로 다시 시작 컷씬을 생성합니다.
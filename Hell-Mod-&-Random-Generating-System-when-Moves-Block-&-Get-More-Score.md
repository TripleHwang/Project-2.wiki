## 1. 개요
`움직일 때마다 블럭을 바꿔서 미칠 듯이 어려운 모드인 Hell Mod를 만드는 기능입니다.`

## 2. 적용 스크린샷
![](https://github.com/TripleHwang/Project-2/blob/master/Images/11_1.PNG)

여기서 H를 누르면 헬 모드로 입장합니다.

![](https://github.com/TripleHwang/Project-2/blob/master/Images/13_1.PNG)

![](https://github.com/TripleHwang/Project-2/blob/master/Images/13_2.PNG)

이런 식으로 좌우로 이동할 때마다 블럭이 바뀝니다.

## 3. 코드 스크린샷
1. Hellmode 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/13_3.PNG)

헬 모드 세팅을 합니다.

2. Move 함수

![](https://github.com/TripleHwang/Project-2/blob/master/Images/13_4.PNG)

헬 모드로 세팅되었을 때 한번 실행될 때마다 충돌하지 않으면 블럭을 랜덤으로 바꿉니다. 움직일 때마다 점수도 줍니다.

3. add_cl_lines

![](https://github.com/TripleHwang/Project-2/blob/master/Images/13_5.PNG)

헬 모드 세팅일 때(Start_state == 2) 점수를 더 줍니다.
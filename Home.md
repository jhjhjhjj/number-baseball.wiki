# 1.숫자야구를 활용한 간단한 게임
## 1.2코드 분석
### 1.2.1 baseballgame_1.py

### 랜덤으로 정답 생성
### answer = random.sample(range(1,10),4)
### print("정답은=", answer)


while cntPlayer1 < 3 and cntPlayer2 < 3:                                   #player 둘 중 한명이 먼저 3점 이상을 내야한다
    strikecnt = 0
    ballcnt = 0
    guess = []

    answer = random.sample(range(1, 10), 4)
    print("정답은=", answer)

    for i in range(4):
        input_num = int(input("{}, 1~9까지 숫자를 입력하세요:".format(i)))
        guess.append(input_num)

    for i in range(4):                                                    #입력한 4자리의 숫자를 답인지 비교한다
        if guess[i] == answer[i]:
            strikecnt = strikecnt + 1
        elif guess[i] in answer:
            ballcnt += 1

    print("strike = {}, ball = {}".format(strikecnt, ballcnt))

    if isPlayer1 == True:                                               #player의 게임 순서 true일때만 실행이되고 나머지는 false이므로 실행이 안된다(순서)
        if tmpPlayer1Ball + ballcnt > 0 or strikecnt > 0:                스트라이크는 1개이상, 볼은 4개 이상이면 player에 위치가 바뀌므로 베이스의 값이 오른다
            if (tmpPlayer1Ball + ballcnt) / 4 > 0:
                player1Base += math.trunc((tmpPlayer1Ball + ballcnt) / 4)
                # print("베이스 : {}".format(player1Base))
                tmpPlayer1Ball = (tmpPlayer1Ball + ballcnt) % 4
            if strikecnt > 0:
                player1Base = + strikecnt
            if player1Base >= 4:
                cntPlayer1 += math.trunc(player1Base / 4)
                player1Base = player1Base % 4

        print("Player1 -> 베이스 = {:g}, 스트라이크 = {:g}, 볼 = {:g}, stack_볼 = {:g},  점수 = {:g}".format(
            player1Base, strikecnt, ballcnt, tmpPlayer1Ball, cntPlayer1))
        isPlayer1 = False                                                           #player1은 false player2는 true가 되어 순서가 바뀐다.
        isPlayer2 = True
    elif isPlayer2 == True:
        if tmpPlayer2Ball + ballcnt > 0 or strikecnt > 0:
            if (tmpPlayer2Ball + ballcnt) / 4 > 0:
                player2Base += math.trunc((tmpPlayer2Ball + ballcnt) / 4)
                # print("베이스 : {}".format(player1Base))
                tmpPlayer2Ball = (tmpPlayer2Ball + ballcnt) % 4
            if strikecnt > 0:
                player2Base = + strikecnt
            if player2Base >= 4:
                cntPlayer2 += math.trunc(player2Base / 4)
                player2Base = player2Base % 4

        print("Player2 -> 베이스 = {:g}, 스트라이크 = {:g}, 볼 = {:g}, stack_볼 = {:g},  점수 = {:g}".format(
            player1Base, strikecnt, ballcnt, tmpPlayer1Ball, cntPlayer1))
        isPlayer1 = True
        isPlayer2 = False

    if cntPlayer1 == 3:                                                   #먼저 cntPlayer가 3이 되면 '승리하였습니다'라는 문구가 뜨고 게임이 종료 된다.
        print("player1이 승리하였습니다.")
    elif cntPlayer2 == 3:
        print("player2가 승리하였습니다.")* 
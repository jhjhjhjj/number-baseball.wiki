Welcome to the number-baseball wiki!

import random
import math

# 랜덤으로 정답 생성
# answer = random.sample(range(1,10),4)
# print("정답은=", answer)

# 초기화
cnt = 0
guess = [] #배열
strikecnt = 0 #스트라이크 카운트

isPlayer1 = True  #plyer순서
isPlayer2 = False

player1Base = 0 #베이스 위치
player2Base = 0

tmpPlayer1Ball = 0
tmpPlayer2Ball = 0

cntPlayer1 = 0 #점수
cntPlayer2 = 0

# 게임진행
while cntPlayer1 < 3 and cntPlayer2 < 3: #3점 내기
    strikecnt = 0
    ballcnt = 0
    guess = []

    answer = random.sample(range(1, 10), 4)
    print("정답은=", answer)

    for i in range(4):
        input_num = int(input("{}, 1~9까지 숫자를 입력하세요:".format(i)))
        guess.append(input_num)

    for i in range(4): #답인지 비교하는 구문
        if guess[i] == answer[i]:
            strikecnt = strikecnt + 1
        elif guess[i] in answer:
            ballcnt += 1

    print("strike = {}, ball = {}".format(strikecnt, ballcnt))

    if isPlayer1 == True:
        if tmpPlayer1Ball + ballcnt > 0 or strikecnt > 0:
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
        isPlayer1 = False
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

    if cntPlayer1 == 3:
        print("player1이 승리하였습니다.")
    elif cntPlayer2 == 3:
        print("player2가 승리하였습니다.")
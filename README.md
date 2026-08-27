print('猫牌密码认真')
resolution = int(input('请输入密码'))
num = 20160314

if num == resolution:
    print("密码正确")
    print("欢迎使用cat公司的产品")
    print('你想要做些什么？')
    print("可选  1扫雷 2计算机 ")
    op = int(input("请选择运算编号(1 2)："))
    if op == 1:
        import random

        ROWS = 6
        COLS = 6
        MINE_NUM = 3

        # field：-1=地雷，0~8=周围雷数
        field = [[0] * COLS for _ in range(ROWS)]
        # show面板 #代表未翻开
        show = [['#'] * COLS for _ in range(ROWS)]


        def init_mine():
            cnt = 0
            while cnt < MINE_NUM:
                r = random.randrange(ROWS)
                c = random.randrange(COLS)
                if field[r][c] != -1:
                    field[r][c] = -1
                    cnt += 1


        def count_surround_mine():
            offset = [(-1, -1), (-1, 0), (-1, 1),
                      (0, -1), (0, 1),
                      (1, -1), (1, 0), (1, 1)]
            for r in range(ROWS):
                for c in range(COLS):
                    if field[r][c] == -1:
                        continue
                    total = 0
                    for dr, dc in offset:
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < ROWS and 0 <= nc < COLS:
                            if field[nr][nc] == -1:
                                total += 1
                    field[r][c] = total


        def open(r, c):
            """翻开，返回True代表踩雷"""
            if not (0 <= r < ROWS and 0 <= c < COLS):
                return False
            if show[r][c] != '#':
                return False
            if field[r][c] == -1:
                return True

            show[r][c] = str(field[r][c])
            if field[r][c] == 0:
                offset = [(-1, -1), (-1, 0), (-1, 1),
                          (0, -1), (0, 1),
                          (1, -1), (1, 0), (1, 1)]
                for dr, dc in offset:
                    open(r + dr, c + dc)
            return False


        def is_win():
            hide = 0
            for i in range(ROWS):
                for j in range(COLS):
                    if show[i][j] == '#':
                        hide += 1
            return hide == MINE_NUM


        def print_board():
            print("   " + " ".join(str(x) for x in range(COLS)))
            for i in range(ROWS):
                print(f"{i:2d} " + " ".join(show[i]))


        def main():
            init_mine()
            count_surround_mine()
            print("==== 6×6扫雷｜3个地雷 ====")
            print("输入：行 列，例：1 2")
            while True:
                print_board()
                data = input("\n请输入坐标：").strip()
                try:
                    rr, cc = map(int, data.split())
                except:
                    print("格式错误！输入两个数字空格分开")
                    continue
                if not (0 <= rr < ROWS and 0 <= cc < COLS):
                    print("坐标越界！0~5之间")
                    continue

                boom = open(rr, cc)
                if boom:
                    print("\n💥踩雷！游戏结束")
                    for i in range(ROWS):
                        for j in range(COLS):
                            if field[i][j] == -1:
                                show[i][j] = '*'
                    print_board()
                    break
                # 判断胜利
                if is_win():
                    print_board()
                    print("🎉恭喜，扫雷胜利！")
                    break

        main()
else:
    print("密码错误，退出程序")

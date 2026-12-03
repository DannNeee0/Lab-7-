#1
print('ЗАДАНИЕ 1')
def Calc(A, B, Op):
    if Op == 1:
        return A-B
    if Op == 2:
        return A*B
    if Op == 3:
        return A / B
    else:
        return A + B
while True:
    try:
        N1 = float(input('Введите первое число: '))
        N2 = float(input('Введите второе число: '))
        if N1 != 0 and N2 != 0:
            break
        else:
            print('Значения должны быть ненулевыми')
    except ValueError:
        print('Некорректный ввод, попробуйте ещё раз!')
while True:
    try:
        N3 = int(input('Теперь введите число - операцию над числами: '))
        break
    except ValueError:
        print('Некорректный ввод, попробуйте ещё раз!')
print('Результат:', Calc(N1, N2, N3))
#--------------------------------------------------------------------------------
#2
print('ЗАДАНИЕ 2')
def MinMax(X, Y):
    if X > Y:
        X, Y = Y, X
    return X, Y
while True:
    try:
        A = float(input('Введите 1 число: '))
        B = float(input('Введите 2 число: '))
        C = float(input('Введите 3 число: '))
        D = float(input('Введите 4 число: '))
        break
    except ValueError:
        print('Некорректный ввод, попробуйте ещё раз!')
A, B = MinMax(A, B)
C, D = MinMax(C, D)
A, C = MinMax(A, C)
B, D = MinMax(B, D)
print('Минимальное число:', A)
print('Максимальное число:', D)
#--------------------------------------------------------------------------------
#3
print('ЗАДАНИЕ 3')
def sorrt(A, B):
    print(A, end = ' ')
    if A == B:
        return
    if A < B:
        sorrt(A+1, B)
    if A > B:
        sorrt(A-1, B)
while True:
    try:
        A = int(input('Введите первое число: '))
        B = int(input('Введите второе число: '))
        break
    except ValueError:
        print('Некорректный ввод, попробуйте ещё раз!')   
sorrt(A, B)

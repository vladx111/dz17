# Домашнее задание к работе №17

## Задание 3. Вариант 1

Провести вычислительный эксперимент по сравнению простых сортировок (выбором, пузырьковой, шейкерной, вставками) для различных размеров выборок: 100, 1000, 10000 значений.

## Алгоритм

1. Создать массив целых чисел.
2. Заполнить массив случайными числами.
3. Выполнить сортировку выбором.
4. Выполнить пузырьковую сортировку.
5. Выполнить шейкерную сортировку.
6. Выполнить сортировку вставками.
7. Измерить время выполнения каждой сортировки.
8. Повторить эксперимент для различных размеров массива.
9. Сравнить полученные результаты.

## Блок-схема

![Блок-схема алгоритма](miv.png)

## Код программы

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

void sort_select(int a[], int n);
void sort_bubble(int a[], int n);
void sort_kokteil(int a[], int n);
void sort_insert(int a[], int n);

int main(void)
{
    int a[10000], sizes[] = {100, 1000, 10000};
    int repeats[] = {1000, 20, 3};
    int i, j, k, r, n;
    clock_t start, total;

    printf("N Select Bubble Cocktail Insert (ms)\n");

    for (i = 0; i < 3; i++)
    {
        n = sizes[i];
        printf("%d", n);

        for (k = 1; k <= 4; k++)
        {
            total = 0;

            for (r = 0; r < repeats[i]; r++)
            {
                srand(r + 1);

                for (j = 0; j < n; j++)
                    a[j] = rand() % 10000;

                start = clock();

                if (k == 1) sort_select(a, n);
                if (k == 2) sort_bubble(a, n);
                if (k == 3) sort_kokteil(a, n);
                if (k == 4) sort_insert(a, n);

                total += clock() - start;

                for (j = 1; j < n; j++)
                    if (a[j - 1] > a[j])
                        return 1;
            }

            printf(" %.5f", 1000.0 * total / CLOCKS_PER_SEC / repeats[i]);
        }

        printf("\n");
    }

    return 0;
}

void swap(int a[], int i, int j)
{
    int temp = a[i];
    a[i] = a[j];
    a[j] = temp;
}

void sort_select(int a[], int n)
{
    int i, j, min;

    for (i = 0; i < n - 1; i++)
    {
        min = i;

        for (j = i + 1; j < n; j++)
            if (a[j] < a[min])
                min = j;

        swap(a, i, min);
    }
}

void sort_bubble(int a[], int n)
{
    int i, j;

    for (i = 0; i < n - 1; i++)
    {
        for (j = 0; j < n - i - 1; j++)
        {
            if (a[j] > a[j + 1])
                swap(a, j, j + 1);
        }
    }
}

void sort_kokteil(int a[], int n)
{
    int i, left = 0, right = n - 1;

    while (left < right)
    {
        for (i = left; i < right; i++)
            if (a[i] > a[i + 1])
                swap(a, i, i + 1);

        right--;

        for (i = right; i > left; i--)
            if (a[i] < a[i - 1])
                swap(a, i, i - 1);

        left++;
    }
}

void sort_insert(int a[], int n)
{
    int i, j, temp;

    for (i = 1; i < n; i++)
    {
        temp = a[i];
        j = i;

        while (j > 0 && a[j - 1] > temp)
        {
            a[j] = a[j - 1];
            j--;
        }

        a[j] = temp;
    }
}
```

## Результат выполнения программы

В ходе вычислительного эксперимента были проведены замеры времени выполнения четырех алгоритмов сортировки для массивов размером 100, 1000 и 10000 элементов.

При увеличении количества элементов массива время выполнения всех сортировок увеличивалось. Наименьшее время выполнения показала сортировка вставками, а наибольшее — пузырьковая сортировка.

## Вывод

В ходе выполнения домашнего задания были изучены основные алгоритмы сортировки массивов. Были получены навыки работы с функциями и измерения времени выполнения программы с помощью функции clock(). Проведен сравнительный анализ эффективности алгоритмов сортировки.

---

**Выполнил:** Куцерубов Владслав Сергеевич  
**Группа:** бТИИ-261

# Домашнее задание к работе 14
## Условие:
 Реализуйте функцию, которая находит второй по величине различный элемент массива. 
 
## Код:
```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>

void find_second_max(const int a[], int n) {
    int max1 = a[0];
    int max2 = 0;
    int found = 0;

    for (int i = 1; i < n; i++) {
        if (a[i] > max1) {
            max2 = max1;
            max1 = a[i];
            found = 1;
        }
        else if (a[i] < max1) {
            // Если число меньше главного максимума, проверяем, больше ли оно второго
            if (found == 0 || a[i] > max2) {
                max2 = a[i];
                found = 1;
            }
        }
    }

    if (found == 1) {
        printf("Второй по величине различный элемент: %d\n", max2);
    }
    else {
        printf("Второго по величине различного элемента нет.\n");
    }
}

int main() {
    setlocale(LC_ALL, ".UTF-8");
    int n, i;
    int a[100];

    printf("Введите количество элементов массива (n): ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Некорректный размер массива.\n");
        return 1;
    }

    printf("Введите %d целых чисел:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }
    find_second_max(a, n);
    return 0;
}
```

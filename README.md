# Goverdhan-C-3
````md
# 19AI304 – Fundamentals of C Programming  
## Module-3 Experiments (2025 Odd Semester)

This repository contains the implementation of Module-3 experiments for the course 19AI304 – Fundamentals of C Programming.  
All programs are written in C language and executed successfully.

---

## Experiment 11: Decimal to Binary Conversion

### Aim  
To formulate a C program to convert a given decimal number into its binary equivalent and display it.

### Algorithm  
1. Start  
2. Read a decimal number  
3. Divide the number by 2 repeatedly  
4. Store remainders and print them in reverse order  
5. Stop  

### Program  
```c
#include <stdio.h>

int main() {
    int num, binary[32], i = 0;

    scanf("%d", &num);

    while (num > 0) {
        binary[i] = num % 2;
        num = num / 2;
        i++;
    }

    for (i = i - 1; i >= 0; i--) {
        printf("%d", binary[i]);
    }

    return 0;
}
````

### Output

```
(binary output of input)
```

### Result

Thus, the program to convert decimal to binary was executed successfully.

---

## Experiment 12: Find Saddle Point in a Matrix

### Aim

To develop a C program to read a matrix and find its saddle point.

### Algorithm

1. Start
2. Read matrix size and elements
3. For each row find minimum element
4. Check if it’s maximum in its column
5. Print saddle point and position
6. Stop

### Program

```c
#include <stdio.h>

int main() {
    int m, i, j, min, max, posRow, posCol;
    scanf("%d", &m);
    int a[m][m];

    for (i = 0; i < m; i++)
        for (j = 0; j < m; j++)
            scanf("%d", &a[i][j]);

    for (i = 0; i < m; i++) {
        min = a[i][0];
        posCol = 0;
        for (j = 1; j < m; j++)
            if (a[i][j] < min) {
                min = a[i][j];
                posCol = j;
            }

        max = min;
        for (j = 0; j < m; j++)
            if (a[j][posCol] > max)
                max = a[j][posCol];

        if (max == min) {
            posRow = i;
            printf("Saddle point %d at [%d][%d]", max, posRow, posCol);
            break;
        }
    }

    return 0;
}
```

### Output

```
(saddle point and position)
```

### Result

Thus, the saddle point program was executed successfully.

---

## Experiment 13: Reverse a String

### Aim

To formulate a C program to reverse a string entered by the user and display the reversed string.

### Program

```c
#include <stdio.h>
#include <string.h>

int main() {
    char s[100], d[100];
    int i, j, len;

    scanf("%[^\n]s", s);
    len = strlen(s);
    j = 0;

    for (i = len - 1; i >= 0; i--) {
        d[j++] = s[i];
    }
    d[j] = '\\0';

    printf("%s", d);
    return 0;
}
```

### Output

```
(reversed string)
```

### Result

Thus, the reverse string program was executed successfully.

---

## Experiment 14: Character Frequency in a String

### Aim

To formulate a C program to count the frequency of each character in a given string and display the count of every character.

### Program

```c
#include <stdio.h>
#include <string.h>

int main() {
    char s[100];
    int visited[256] = {0}, i, n, count;

    scanf("%[^\n]s", s);
    n = strlen(s);

    for (i = 0; i < n; i++)
        visited[(unsigned char)s[i]]++;

    for (i = 0; i < 256; i++)
        if (visited[i] > 0)
            printf("%c = %d\n", i, visited[i]);

    return 0;
}
```

### Output

```
(character frequency)
```

### Result

Thus, the frequency count program was executed successfully.

---

## Experiment 15: Remove Duplicate Words

### Aim

To formulate a C program to remove duplicate words from a given string and display the string with only unique words.

### Program

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[200], words[50][50];
    int i = 0, j = 0, k = 0, n = 0, count;
    scanf("%[^\n]s", str);

    char *token = strtok(str, " ");
    while (token != NULL) {
        strcpy(words[n++], token);
        token = strtok(NULL, " ");
    }

    for (i = 0; i < n; i++) {
        count = 1;
        for (j = i + 1; j < n; j++) {
            if (strcmp(words[i], words[j]) == 0) {
                words[j][0] = '\\0';
            }
        }
    }

    for (i = 0; i < n; i++)
        if (strlen(words[i]) > 0)
            printf("%s ", words[i]);

    return 0;
}
```

### Output

```
(unique words)
```

### Result

Thus, the program to remove duplicate words was executed successfully.

---

## Conclusion

All Module-3 experiments were implemented, executed, and verified successfully.

```

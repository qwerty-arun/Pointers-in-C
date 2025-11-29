# "Pointers can be made to work if you fiddle with them long enough. If you fiddle with anything long enough you will ultimately mess it."

---

# <u>Introduction to Pointers</u>

## The & and \* Operators

- `int i = 3`
- This declaration tells the C compiler to: (a) Reserve space in memory to hold the integer value, (b) Associate the name `i` with this memory location and (c) Store the value `3` at this location

- `&` is the `address of` operator
- `*` is the `value at address` operator

### Program 1

```c
int main(){
    int i = 3;
    printf("\nAddress of i = %u", &i);
    printf("\nValue of i = %u", i);
}
```

```bash
Address of i = 872322204
Value of i = 3
```

### Program 2

```c
int main(){
    int i = 3;
    printf("\nAddress of i = %u", &i);
    printf("\nValue of i = %u", i);
    printf("\nValue of i = %u", *(&i));
}
```

```bash
Address of i = 4271077676
Value of i = 3
Value of i = 3
```

- `int* j` would mean, the value at the address contained in `j` is an `int`
- `j` points to an integer.

### Program 3

```c
int main(){
    int i = 3;
    int *j = &i;
    printf("\nAddress of i = %u", &i);
    printf("\nAddress of i = %u", j);
    printf("\nAddress of j = %u", &j);
    printf("\nValue of j = %d", j);
    printf("\nValue of i = %d", i);
    printf("\nValue of i = %d", *(&i));
    printf("\nValue of i = %d", *j);
}
```

```bash
Address of i = 39169804
Address of i = 39169804
Address of j = 39169792
Value of j = 39169804
Value of i = 3
Value of i = 3
Value of i = 3
```

- Pointers always contain whole numbers.
- Pointers are variables that contain addresses, and since addresses are always whole numbers, pointers would always contain whole numbers.

- `float *s` doesn't mean that `s` is going to contain a floating-point value. What it means is, `s` is going to contain the address of a floating point value.

### Program 4

```c
int main(){
    int i = 3;
    int *j = &i;
    int **k = &j;

    printf("\nAddress of i = %u", &i);
    printf("\nAddress of i = %u", j);
    printf("\nAddress of i = %u", *k);
    printf("\nAddress of j = %u", &j);
    printf("\nAddress of j = %u", k);
    printf("\nAddress of k = %u", &k);

    printf("\n\nValue of j = %u", j);
    printf("\nValue of k = %u", k);
    printf("\nValue of i = %d", i);
    printf("\nValue of i = %d", *(&i));
    printf("\nValue of i = %d", *j);
    printf("\nValue of i = %d", **k);
}
```

```bash
Address of i = 2871589500
Address of i = 2871589500
Address of i = 2871589500
Address of j = 2871589488
Address of j = 2871589488
Address of k = 2871589480

Value of j = 2871589500
Value of k = 2871589488
Value of i = 3
Value of i = 3
Value of i = 3
Value of i = 3
```

## The Jargon of Pointers

```c
int a = 35;
int *b = &a;
```

- `b` contains address of an `int`
- `b` is an `int` pointer
- `b` points to an int
- Value at address contained in `b` is an `int`
- `b` is a pointer which points in the direction of an `int`

## char, int and float pointers

### Program 5

```c
int main(){
    char c, *cc;
    int i, *ii;
    float f, *ff;

    c = 'A';
    i = 54;
    f = 3.14;
    cc = &c;
    ii = &i;
    ff = &f;

    printf("\nAddress contained in cc = %u", cc);
    printf("\nAddress contained in ii = %u", ii);
    printf("\nAddress contained in ff = %u", ff);
    printf("\nValue of c = %u", *cc);
    printf("\nValue of i = %u", *ii);
    printf("\nValue of f = %u", *ff);

}
```

```bash
Address contained in cc = 1837805383
Address contained in ii = 1837805376
Address contained in ff = 1837805372
Value of c = 65
Value of i = 54
Value of f = 4202623
```

- Address of first byte is often known as the base address.

### Program 6

```c
int main(){
    int i = 23;
    float a = 2.22;
    char *ii, *aa;
    ii = (char*)&i;
    aa = (char*)&a;
    printf("\nAddress contained in ii = %u", ii);
    printf("\nAddress contained in aa = %u", aa);
    printf("\nValue at the address contained in ii = %d", *ii);
    printf("\nValue at the address contained in aa = %d", *aa);
}
```

```bash
Address contained in ii = 3156452844
Address contained in aa = 3156452840
Value at the address contained in ii = 23
Value at the address contained in aa = 123
```

- Notice that the second value is wrong.
- If we wish to access an integer value stored in a variable using its address, it's necessary that the address be stored in an integer pointer.

## Passing Addresses to Functions

### Program 7 (Call by value)

```c
void swapv (int x, int y){
    int t;
    t = x;
    x = y;
    y = t;
    printf("\nx = %d", x);
    printf("\ny = %d", y);
}
int main(){
    int a = 10;
    int b = 20;
    swapv(a, b);
    printf("\na = %d", a);
    printf("\nb = %d", b);
}
```

```bash
x = 20
y = 10
a = 10
b = 20
```

### Program 8

```c
void swapv (int* x, int* y){
    int t;
    t = *x;
    *x = *y;
    *y = t;
}
int main(){
    int a = 10;
    int b = 20;
    swapv(&a, &b);
    printf("\na = %d", a);
    printf("\nb = %d", b);
}
```

```bash
a = 20
b = 10
```

### Program 9

```c
void area_peri(int r, float* a, float* p){
    *a = 3.14 * r * r;
    *p = 2 * 3.14 * r;
}

int main(){
    int radius;
    float area, perimeter;
    printf("Enter radius of a circle\n");
    scanf("%d", &radius);
    area_peri(radius, &area, &perimeter);
    printf("Area = %f", area);
    printf("Perimeter = %f", perimeter);
}
```

```bash
Enter radius of a circle
1
Area = 3.140000
Perimeter = 6.280000
```

## Functions Returning Pointers

### Program 10

```c
int* func(){
    int i = 20;
    return &i;
}

int main(){
    int* p;
    p = func();
    printf("\n%u", p);
    printf("\n%d",*p);
}
```

- The above gives an error: Segmentation Fault
- `i` dies after returning.
- Make sure you declare `i` as `static`.
- `static int i = 20;`

## Solved Problems

### Program 11

```c
void junk(int i, int* j){
    i = i * i;
    *j = *j * *j;
}

int main(){
    int i = -5, j = -2;
    junk(i, &j);
    printf("\ni = %d and j = %d",i, j);
}
```

```bash
i = -5 and j = 4
```

### Program 12

```c
int main(){
    int a, b = 5;
    a = b + NULL;
    printf("%d", a);
}
```

```bash
ERROR!
/tmp/EVutBYlSRT/main.c: In function 'main':
/tmp/EVutBYlSRT/main.c:6:7: error: assignment to 'int' from 'void *' makes integer from pointer without a cast [-Wint-conversion]
    6 |     a = b + NULL;
      |       ^
```

- In C, NULL is defined as:

```c
#define NULL ((void*)0)
```

- Change `a` to `*a` to solve the issue. The output then becomes:

```bash
5
```

### Program 13

```c
int main(){
    printf("%d %d", sizeof(NULL), sizeof(""));
    return 0;
}
```

```bash
8 1
```

- size of NULL, we are speaking of finding out size of ((void\*)0) and pointers always take 8 bytes.
- the string `""` still contains `\0`. Therefore, it takes 1 byte.

### Program 14

```c
int main(){
    float a = 7.999999;
    float *b, *c;
    b = &a;
    c = b;
    printf("\n%u %u %u", &a, b, c);
    printf("\n%f %d %d %d", a, *(&a), *b, *c);
}
```

```bash
1741731500 1741731500 1741731500
4202509 0 0 0
```

- Don't use printf() to truncate a float value to an integer using %d.
- Vice Versa is also true. It won't print `7.000000`.

```c
int i = 7;
printf("%f", i);
```

- will print `0.000000` as output.

### Program 15

```c
int* check(int i, int j){
    int *p, *q;
    p = &i;
    q = &j;
    if(i >= 45)
        return p;
    else
        return q;
}
int main(){
    int *c;
    c = check(10, 20);
    printf("c = %u", c);
}
```
- gives:
```bash
c = 1992063624
```

### Program 15 v2
```c
#include <stdio.h>

int* check(int i){
    int* p = &i;
    return p;
}
int main(){
    int *c;
    c = check(10);
    printf("c = %u\n", c);
    printf("value at c = %d", *c);
}
```

- gives

```bash
c = 2676074524
value at c = 10
```

### Program 15 v3
```c
#include <stdio.h>

int* check(){
    int i = 30;
    int* p = &i;
    return p;
}
int main(){
    int *c;
    c = check();
    printf("c = %u\n", c);
    printf("value at c = %d", *c);
}
```

- gives:
```bash
c = 2306148580
value at c = 32767
```
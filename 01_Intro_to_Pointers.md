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
4291786508 4291786508 4291786508
7.999999 4202509 0 0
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

### Program 16

```c
float* jamboree (float* r){
    r = r + 1;
    return r;
}

int main(){
    float* jamboree(float*);
    float p = 23.5, *q;
    q = &p;
    printf("\nq before call = %u", q);
    q = jamboree(&p);
    printf("\nq after call = %u", q);
}
```

```bash
q before call = 385233780
q after call = 385233784
```

---

# Answer the following:

1. Can you write another expression which does the same job as ++\*ptr;

> `(*ptr)++`

2. Are the expressions `*ptr++` and `++*ptr` same?

> No. `*ptr++` increments the pointer and not the value pointed by it, whereas, `++*ptr` increments the value being pointed to by `ptr`.

3. Where can pointers can be used?

> Accessing array or string elements, dynamic memory allocation, call by reference, implementing linked list, trees, graphs and many other data structures.

4. Would the following program give a compilation error?

```c
int main(){
    float i = 10, *j;
    void *k;
    k = &i;
    j = k;
    printf("\n%f", *j);
}
```

> No. Here no typecasting is required while assigning the value to and from `k` because conversions are applied automatically when other pointer types are assigned to and from `void*`.

5. Would the program compile?

```c
int main(){
    int a = 10, *j;
    void* k;
    j = k = &a;
    j++;
    k++;
    printf("\n%u %u", j, k);
}
```

> Yes, it would.

```bash
2554650544 2554650541
```

6. Would the prgm give any compilation error?

```c
#include <stdio.h>

int main(){
    int* p1, i = 25;
    void* p2;
    p1 = &i;
    p2 = &i;
    p1 = p2;
    p2 = p1;
    return 0;
}
```

> No

7. Would the prgm compile?

```c
#include <stdio.h>

int main(){
    float* p1, i = 25.50;
    char* p2;
    p1 = &i;
    p2 = &i;
    return 0;
}
```
> No. error: assignment to ‘char *’ from incompatible pointer type ‘float *’ [-Wincompatible-pointer-types]

8. What is a null pointer?
> C defines a special pointer value that is guaranteed not to point to any object or function of that type.

9. What is the difference between a null pointer, a NULL macro, the ASCII NULL character and null string?
> A null pointer is a pointer, which doesn't point anywhere. `int* p = NULL;` Dereferencing it will lead to undefined behavior (segmentation fault).
> A NULL macro is used to represent the null pointer in source code. It has a value (void*(0)) associated with it. In C++, it is 0.
> The ASCII NULL character has all its bits as 0 but doesn't have any relationship with the null pointer. The character with value 0, used as string terminator in C-style strings. `char c = '\0';`. `char s[] = "abc";` is stored as 'a' 'b' 'c' '\0'
> The null string is just another name for an empty string "".

10. In which header file is the NULL macro defined.
> In files "stdio.h" and "stddef.h".

11. Is a NULL pointer same as an uninitialized pointer?
> No

12. What does error "NULL Pointer Assignment" mean and what causes this error?
> Refers to a runtime error that occurs when a program attempts to write data to a memory location pointed to by a null pointer.
> Causes: Dereferencing an uninitialized pointer, dereferencing a NULL pointer, memory allocation failure and using a dangling pointer.

13. What do the following declarations stand for?
```c
int ***i;
float **j;
char ****k;

void f(int*, char*);
float* f(float*, float**);
int** h(float*, char**);
```
> `i` is a pointer to a pointer to a pointer to an int.
> `j` is a pointer to a pointer to a float.
> `k` is a pointer to a pointer to a pointer to a pointer to a char.
> `f` is a function which receives an `int` pointer and a `char` pointer and returns nothing.
> `g` is a function which receives a `float` pointer and a pointer to a `float` pointer and in turns returns a float pointer.
> `h` is a function which receives a `float` pointer and a pointer to a `char` pointer and in turn returns a pointer to an `int` pointer.

---

# Exercise

### Program 1

```c
int main(){
    int a, *b, **c, ***d, ****e;
    a = 10;
    b = &a;
    c = &b;
    d = &c;
    e = &d;
    printf("a = %d b = %u c = %u d = %u e = %u\n", a, b, c, d, e);
    printf("%d %d %d", a, a+*b, **c + ***d + ****e);
}
```

```bash
a = 10 b = 733459924 c = 733459912 d = 733459904 e = 733459896
10 20 30
```

### Program 2

```c
int main(){
    char c = 'Z', *cc = &c;
    int i = 15;
    long l = 7777;
    float f = 3.14;
    printf("\nc = %c cc = %u", *cc, cc);
    printf("\ni = %d cc = %u", *cc, cc);
    printf("\nl = %ld cc = %u", *cc, cc);
    printf("\nf = %f cc = %u", *cc, cc);
}
```

```bash
c = Z cc = 1927163283
i = 90 cc = 1927163283
l = 90 cc = 1927163283
f = 0.000000 cc = 90
```

### Program 3
```c
int power(int** ptr){
    int b;
    b = **ptr * **ptr;
    return b;
}

int main(){
    int a = 5, *aa = &a;
    a = power(&aa);
    printf("%d", a);
}
```

### Program 4
```c
int main(){
    char *c = 4000;
    int *i = 4000;
    long *l = 4000;
    float *f = 4000;
    double *d = 4000;
    printf("c=%u, c+1=%u", c, c+1);
    printf("i=%u, i+1=%u", i, i+1);
    printf("l=%u, l+1=%u", l, l+1);
    printf("f=%u, f+1=%u", f, f+1);
    printf("d=%u, d+1=%u", d, d+1);
}
```

```bash
c=4000, c+1=4001
i=4000, i+1=4004
l=4000, l+1=4008
f=4000, f+1=4004
d=4000, d+1=4008
```

### Program 5
```c
int main(){
    int i = 10, j = 20, diff;
    diff = &j - &i;
    printf("Address of i = %u, Address of j = %u\n", &i, &j);
    printf("Difference of addresses of i and j is %d\n", diff);
}
```

```bash
Address of i = 40176488, Address of j = 40176484
Difference of addresses of i and j is -1
```

### Program 6

```c
int main(){
    int *i, *j;
    j = i * 2;
    printf("j = %u", j);
}
```

```bash
error: invalid operands of types 'int*' and 'int' to binary 'operator*'
``` 

### Program 7

```c
int main(){
    int i = 10;
    printf("\nValue of i = %d Address of i = %u", i, &i);
    &i = 7300;
    printf("\nNew Value of i = %d New Address of i = %u", i, &i);
}
```

```bash
ERROR!
/tmp/8gSbjzIxNn/main.cpp: In function 'int main()':
/tmp/8gSbjzIxNn/main.cpp:7:5: error: lvalue required as left operand of assignment
    7 |     &i = 7300;
      |     ^~
```

### Program 8

```c
float a = 3.14;
float **z;
float **y;
float ***x;
float ****v;
float ****w;

float**** fun2(float *** x)
{
    w = &x;
    return w;
}

float** fun1(float *z){
    y = &z;
    v = fun2(&y);
    return **v;
}

int main(){
    z = fun1(&a);
    printf("%u %f", z, **z);
}
```

```bash
1524770440 3.140000
```

---
# State True of False

- Multiplication of a pointer and an `unsigned` integer is allowed. `False`
- Address of a `float` can be assigned to a `char` pointer. `True, by type casting.`
- A `float` pointer always contains a whole number. `True`

- A pointer `p` contains address of a pointer to a pointer to an integer pointer. To reach the integer value, we should use `****p`. `True`

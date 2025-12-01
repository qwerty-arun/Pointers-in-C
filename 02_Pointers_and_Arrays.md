# "No matter how much time you have spend with pointers you would always find some application of it that would leave you guessing."

---

# Pointers and Arrays

- An array is a collection of similar elements stored in adjacent memory locations.
- Before using an array, its type and size must be declared. `int arr[30];`
- Elements are always stored in contiguous memory locations.
- `int num[6] = {2, 4, 12, 5, 45, 5};`
- `int n[] = {2, 3, 54, 7};`
- If array elements are not given any specific values, they are supposed to contain garbage values.

### Program 0
```c
int main(){
    int i = 3, *x;
    float j = 1.5, *y;
    char k = 'c', *z;

    printf("Value of i = %d", i);
    printf("Value of j = %f", j);
    printf("Value of k = %c", k);

    x = &i; y = &j; z = &k;

    printf("Value of x = %u", x);
    printf("Value of y = %u", y);
    printf("Value of z = %u", z);

    x++; y++; z++;

    printf("Value of x + 1 = %u", x);
    printf("Value of y + 1 = %u", y);
    printf("Value of z + 1 = %u", z);

    return 0;
}
```

```bash
Value of i = 3
Value of j = 1.500000
Value of k = c
Value of x = 3640564004
Value of y = 3640564000
Value of z = 3640563999
Value of x + 1 = 3640564008
Value of y + 1 = 3640564004
Value of z + 1 = 3640564000
```

- Addition and Subtraction of a number from a pointer is allowed.

### Never do the following operations:

- Addition of two pointers
- Multiplying a pointer with a number
- Dividing a pointer with a number

## Two important facts

- Array elements are always stored in contiguous memory locations.
- A pointer when incremented always points to an immediately next location of its type.

### Program 1
```c
#include <stdio.h>

int main(){
    int a[] = {1, 2, 3, 4, 5};
    for(int i = 0; i < sizeof(a)/sizeof(int); i++){
        printf("%u\n", &a[i]);
    }
    return 0;
}
```

```bash
1756924096
1756924100
1756924104
1756924108
1756924112
```

### Program 2
```c
#include <stdio.h>

int main(){
    int a[] = {1, 2, 3, 4, 5};
    int *j;
    j = &a[0];
    for(int i = 0; i < sizeof(a)/sizeof(int); i++){
        printf("Address: %u\n", &a[i]);
        printf("Element: %u\n", *j);
        j++;
    }
    return 0;
}
```

```bash
Address: 745818976
Element: 1
Address: 745818980
Element: 2
Address: 745818984
Element: 3
Address: 745818988
Element: 4
Address: 745818992
Element: 5
```

- Accessing array elements using pointers is always faster than accessing them by subscripts.

## Pass an entire array to a function

### Program 3
```c
void display(int *j, int n){
    for(int i = 0; i < n; i++){
        printf("Element = %d", *j);
        j++;
    } 
}
int main(){
    int num[] = {1, 2, 32, 44, 87};
    display(&num[0], sizeof(num)/sizeof(int));
}
```

```bash
Element = 1
Element = 2
Element = 32
Element = 44
Element = 87
```

## Imp concept
- `num[i]`, `*(num+i)`, `i[num]`, `*(i+num)` are all same.

### Program 4

```c
#include <stdio.h>

int main(){
    int num[5] = {1, 2, 32, 44, 87};
    for(int i = 0; i < 5; i++){
        printf("\nAddress = %d ", &num[i]);
        printf("Element = %d ", num[i]);
        printf("%d ", *(num+i));
        printf("%d ", *(i+num));
        printf("%d ", i[num]);
    } 
}
```

```bash
Address = 447369296 Element = 1 1 1 1 
Address = 447369300 Element = 2 2 2 2 
Address = 447369304 Element = 32 32 32 32 
Address = 447369308 Element = 44 44 44 44 
Address = 447369312 Element = 87 87 87 87 
```
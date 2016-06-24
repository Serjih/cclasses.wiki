# cclasses - how to use
## 1. Create a cclass
### 1.1. my_class.h
```C
#ifndef MY_CLASS_H
#define MY_CLASS_H
#include "cclasses.h"

// class definition
cclass_(MyClass) {
    // fields
    int     _a;
    char    _b[12];
    
    // methods
    method_def_(int,    get_a, MyClass) without_args;
    method_def_(char*,  get_b, MyClass) without_args;
    method_def_(void,   set_a, MyClass) with_(int i);
    method_def_(void,   set_b, MyClass) with_(const char* str);
};

constructor_(MyClass)(int a, char* b);
destructor_(MyClass);

#endif // MY_CLASS_H
```

If we replaces all macroses, we'll see following code:
```C
#ifndef MY_CLASS_H
#define MY_CLASS_H
#include "cclasses.h"

// class definition
struct _MyClass_t;
typedef struct _MyClass_t* MyClass;
struct _MyClass_t {
    // fields
    int     _a;
    char    _b[12];
    
    // methods
    int     (*get_a)(MyClass self);
    char*   (*get_b)(MyClass self);
    void    (*set_a)(MyClass self, int i);
    void    (*set_b)(MyClass self, const char* str);
};

MyClass new_MyClass(int a, char* b);
void delete_MyClass(MyClass self);

#endif // MY_CLASS_H
```

### 1.2. my_class.c
```C
#include "my_class.h"
#include <stdlib.h> // malloc
#include <string.h> // strncpy


method_body_(int, get_a, MyClass) without_args {
    return self->_a;
}

method_body_(char*, get_b, MyClass) without_args {
    return self->_b;
}

method_body_(void, set_a, MyClass) with_(int i) {
    self->_a = i;
}

method_body_(void, set_b, MyClass) with_(const char* str) {
    strncpy(self->_b, str, 12);
}


constructor_(MyClass)(int a, char* b) {
    new_self_(MyClass);

    self->_a = a;
    strncpy(self->_b, b, 12);

    init_method_(get_a);
    init_method_(get_b);
    init_method_(set_a);
    init_method_(set_b);

    return self;
}

destructor_(MyClass) {
    free(self);
}
```

Without macroses this code looks like this:
```C
#include "my_class.h"
#include <stdlib.h> // malloc
#include <string.h> // strncpy


static int _get_a(MyClass self) {
    return self->_a;
}

static char* _get_b(MyClass self) {
    return self->_b;
}

static void _set_a(MyClass self, int i) {
    self->_a = i;
}

static void _set_b(MyClass self, const char* str) {
    strncpy(self->_b, str, 12);
}


MyClass new_MyClass(int a, char* b) {
    MyClass self = (MyClass) malloc(sizeof (struct _MyClass_t));

    self->_a = a;
    strncpy(self->_b, b, 12);

    self->get_a = _get_a;
    self->get_b = _get_b;
    self->set_a = _set_a;
    self->set_b = _set_b;

    return self;
}

void delete_MyClass(MyClass self) {
    free(self);
}
```
## 2. Create objects
### main.c
```C
#include <stdio.h>
#include "my_class.h"

int main() {
    MyClass o_1 = new_(MyClass)(345, "ass");
    MyClass o_2 = new_(MyClass)(754, "das");

    printf("o_1 = MyClass(%d, %s)\n", o_1->get_a(o_1), o_1->get_b(o_1));
    printf("o_2 = MyClass(%d, %s)\n", o_2->get_a(o_2), o_2->get_b(o_2));

    o_1->set_a(o_1, 1234);
    o_1->set_b(o_1, "asd");

    o_2->set_a(o_2, 4321);
    o_2->set_b(o_2, "fgh");

    printf("o_1 = MyClass(%d, %s)\n", o_1->get_a(o_1), o_1->get_b(o_1));
    printf("o_2 = MyClass(%d, %s)\n", o_2->get_a(o_2), o_2->get_b(o_2));

    delete_(MyClass)(o_1);  // dynamic memory allocates for all objects of cclasses
    delete_(MyClass)(o_2);  // then always free them!

    return 0;
}
```
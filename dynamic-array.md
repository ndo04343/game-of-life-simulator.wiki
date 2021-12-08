```c
#define MALLOC(p, s)
#define REALLOC(p, s)

void *create_arr(unsigned int size, size_t element_size);
void *arr_doubling(void *arr, unsigned int size, size_t element_size);
void *arr_cut_in_half(void *arr, unsigned int size, size_t element_size);
```

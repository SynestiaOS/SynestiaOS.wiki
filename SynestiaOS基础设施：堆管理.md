# SynestiaOS基础设施：堆管理

本篇文档介绍 SynestiaOS 中内核态内存堆的管理，涉及到堆的初始化、堆分配和堆的回收。SynestiaOS 中的堆是通过List链表管理的，关于List的介绍可以跳转[这里]()。堆的定义位于`SynestiaOS/SourceCode/Kernel/include/kheap.h` 和 `SynestiaOS/SourceCode/Kernel/include/kheap.c` 。



### 基础数据结构

每一个堆使用如下结构体抽象：

```c
typedef struct HeapArea {
  uint32_t size;
  ListNode list;
} __attribute__((packed)) HeapArea;
```

- size代表该段堆的大小是多少
- list字段将所有的堆连接成为一个链表，用于管理



堆管理中，定义了两个全局指针：

```c
HeapArea *usingListHead;
HeapArea *freeListHead;
```

- `usingListHead` 将所有分配了的堆空间连接成一个链表。
- `freeListHead` 将所有的空闲的堆空间连接成一个链表。



### 堆的初始化

堆的初始化代码如下：

```c
KernelStatus kheap_init() {
  kheap_set_alloc_callback(default_heap_alloc_func);
  kheap_set_free_callback(default_heap_free_func);

  uint32_t heap_address = (uint32_t)&__HEAP_BEGIN;
  freeListHead = (HeapArea *)heap_address;
  freeListHead->size = 0;
  freeListHead->list.prev = nullptr;

  HeapArea *freeArea = (HeapArea *)(heap_address + sizeof(HeapArea));
  freeArea->size = (ALL_PHYSICAL_MEM_SIZE - (uint32_t)(char *)heap_address - 2 * sizeof(HeapArea)); // all memory
  freeListHead->list.next = &freeArea->list;
  freeArea->list.next = nullptr;
  freeArea->list.prev = &freeListHead->list;

  usingListHead = nullptr;

  return OK;
}
```

- 首先获取 `heap` 堆的起始地址，在内存分配的文档中可以知道页表之后的剩余的物理内存就全部是堆的空间了，起始地址是 `__HEAP_BEGIN`。

- 之后全局的 `freeListHead` 指向 `__HEAP_BEGIN`，`freeListHead`的类型是 `HeapArea *`，接着就初始化 `size` 字段和 `list` 字段。此时内存的布局如下：

  ![](./imgs/Heap/heap1.png)

- 从上图中可以看出来最下面的 `FREE` 区域就全部是空闲的堆空间了，于是接下来就定义一个 `freeArea` 来管理这块内存，它的起始地址从上图中可以看出是 `heap_address` 再往下偏移一个 `HeapArea` 的大小；由于又使用了一个 `freeArea` 来管理这块内存区域，所以size大小就是所有剩余的物理内存大小减去两个 `HeapArea`。此时的内存布局如下：

  ![](./imgs/Heap/heap2.png)

- 管理好这一大块内存之后，就将这块内存连接到 `freeListHead` 链表上。因为这里是一开始的堆的初始化，所以没有使用的堆，就将 `usingListHead` 设置为 `nullptr`。

  


















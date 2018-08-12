Linux进程调度(1)：CFS调度器的设计框架 https://blog.csdn.net/zhoudaxia/article/details/7375668
Xinxin 大局逻辑清晰，语言易懂 

https://blog.csdn.net/pwl999/article/details/78817899
Xinxin 名词解释


volatile 共享内存，强读写一致，无cpu cache，多线程


```c
struct rb_node
{
	unsigned long  rb_parent_color;
#define	RB_RED		0
#define	RB_BLACK	1
	struct rb_node *rb_right;
	struct rb_node *rb_left;
} __attribute__((aligned(sizeof(long))));
    /* The alignment might seem pointless, but allegedly CRIS needs it */
 
struct rb_root
{
	struct rb_node *rb_node;
};

```
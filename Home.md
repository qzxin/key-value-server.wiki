详细思路请参阅： [key-value 多线程服务器的Linux C++实现](http://blog.csdn.net/quzhongxin/article/details/46927785)

设计一个基于Socket或基于HTTP的服务器，服务内容是提供一种简单的key/value映射关系的管 理与查询
下面的所有操作都是通过结构体Node来传递的： 
    struct Node {
        char key[KEY_SIZE];
        char value[VALUE_SIZE];
    };
上面出现的两个常数你们自己设计。

本场景中需要client和server两个程序。 client:
client端只有两种操作：
    int AddNode(const struct Node *node); // 将指定的node保存到server上，需要key和value都 完整
    int GetNode(struct Node *node); // 输入的node需要有完整的key，server负责将这个key对应 的value填到node中，或返回不存在

server: server端就是接收client的两种请求，然后要么保存node要么查询node并返回值。 server端怎么保存node不作要求，但要达到以下的几点：
1. 如果将所有node都保存在内存中，那么当内存中的数据太多时，需要定期将node保存成磁盘文件。
2. client端在执行AddCell时，如果对应的key已经存在于server端，那么覆盖原有的值。

一种参考的设计：
1. server端用二叉树或哈希表来存放node，当node数达到某个阈值时，将当前内存中的所有node按顺序保存到磁盘文件中。
2. 在内存中保存所有的磁盘文件的列表。
3. 每次查找时，先查找内存中的node，如果没有的话，再依次查找每个文件（二分查找）。

进阶设计：
1. 用LRU cache去加速查找磁盘文件的速度。
2. 考虑如何支持多个client同时访问，如何用互斥锁等工具来避免数据被破坏。
3. 在整个传递过程中增加超时机制。
4. 用bloomfilter去加速查找磁盘文件的速度。
5. 如果server程序有可能意外退出，如何保证未写入磁盘的node在重启server可以被成功恢复。
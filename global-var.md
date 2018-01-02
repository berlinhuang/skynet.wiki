- static struct handle_storage *H = NULL;
- static unsigned int HARBOR = ~0;
- static struct global_queue *Q = NULL;
- static struct modules * M = NULL;
- static struct timer * TI = NULL;
- static struct socket_server * SOCKET_SERVER = NULL;
- static struct skynet_node G_NODE;


```C++
struct modules {
	int count;
	struct spinlock lock;
	const char * path;
	struct skynet_module m[MAX_MODULE_TYPE];
};

struct handle_storage {
	struct rwlock lock;

	uint32_t harbor;
	uint32_t handle_index;
	int slot_size;
	struct skynet_context ** slot;
	
	int name_cap;
	int name_count;
	struct handle_name *name;
};



```

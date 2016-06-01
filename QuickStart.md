rpcx Quick Start

### What is rpcx
rpcx is a distributed RPC framework like [Alibaba Dubbo](http://dubbo.io/) and [Weibo Motan](https://github.com/weibocom/motan). It is developed based on Go net/rpc and provides extra governance features.

Although those Go RPC frameworks work well, but their function is relatively simple and only implement end-to end communications. Some product features of service management functions are lack, such as service discovery, Load balancing, fault tolerance. 

rpcx is a distributed、plugable RPC framework with governance (service discovery、load balancer、fault tolerance、monitor, etc.).

### Features

* **bases on net/rpc**. a Go net/prc project can be converted rpcx project whit few changes.
* **Plugable**. Features are implemented by Plugins such as service discovery.
* Commnuicates with **TCP/HTTP** long connections.
* support **many codec**. for example, Gob、Json、MessagePack、gencode、ProtoBuf等
* **Service dicovery**. support ZooKeeper、Etcd.
* **Fault tolerance**：Failover、Failfast、Failtry
* **Load banlancer**：support randomSelecter, RoundRobin, consistent hash etc.
* **Scalable**
* Other: **metrics、log**
* **Authorization**

### Architecture
rpcx contains three roles : RPC Server，RPC Client and Registry (optional).
* Server registers services on Registry
* Client queries service list and select a server from server list returned from Registry.
* When a Server is down, Registry can remove this server and then client can remove it too.

![](https://raw.githubusercontent.com/smallnest/rpcx/master/_documents/images/architecture1.png)

So far rpcx support zookeeper, etcd as Registry，Consul support is experimental。

Registry is optional. If you don't need a registry, The architecture becomes:
![](https://raw.githubusercontent.com/smallnest/rpcx/master/_documents/images/architecture2.png)

Even you can implement a simple end-toend architecture just like the below:
![](https://raw.githubusercontent.com/smallnest/rpcx/master/_documents/images/architecture3.png)

### Message
Client sends requests to Server. Requests contains ServiceMethod, Seq and Argument.
![](https://raw.githubusercontent.com/smallnest/rpcx/master/_documents/images/request.png)

Server receives requests and parses them. It calls the service according to ServiceMethod and Argument in requests.
And It returns a response which contains ServiceMethod, Seq, Error and Result.

![](https://raw.githubusercontent.com/smallnest/rpcx/master/_documents/images/response.png)

### How to implemenmt a server

```go
package main

import (
	"time"

	"github.com/rcrowley/go-metrics"
	"github.com/smallnest/rpcx"
	"github.com/smallnest/rpcx/plugin"
)

type Args struct {
	A int `msg:"a"`
	B int `msg:"b"`
}

type Reply struct {
	C int `msg:"c"`
}

type Arith int

func (t *Arith) Mul(args *Args, reply *Reply) error {
	reply.C = args.A * args.B
	return nil
}

func (t *Arith) Error(args *Args, reply *Reply) error {
	panic("ERROR")
}

func main() {
	server := rpcx.NewServer()
	plugin := &plugin.ZooKeeperRegisterPlugin{
		ServiceAddress:   "tcp@127.0.0.1:8972",
		ZooKeeperServers: []string{"127.0.0.1:2181"},
		BasePath:         "/rpcx",
		Metrics:          metrics.NewRegistry(),
		Services:         make([]string, 1),
		UpdateInterval:   time.Minute,
	}
	plugin.Start()
	server.PluginContainer.Add(plugin)
	server.RegisterName("Arith", new(Arith))
	server.Serve("tcp", "127.0.0.1:8972")
}
```
### How to implement a client
```go
package main

import (
	"fmt"
	"time"

	"github.com/smallnest/rpcx"
	"github.com/smallnest/rpcx/clientselector"
)

type Args struct {
	A int `msg:"a"`
	B int `msg:"b"`
}

type Reply struct {
	C int `msg:"c"`
}

func main() {
	//basePath = "/rpcx/" + serviceName
	s := clientselector.NewZooKeeperClientSelector([]string{"127.0.0.1:2181"}, "/rpcx/Arith", 2*time.Minute, rpcx.RandomSelect, time.Minute)
	client := rpcx.NewClient(s)

	args := &Args{7, 8}
	var reply Reply

	for i := 0; i < 1000; i++ {
		err := client.Call("Arith.Mul", args, &reply)
		if err != nil {
			fmt.Printf("error for Arith: %d*%d, %v \n", args.A, args.B, err)
		} else {
			fmt.Printf("Arith: %d*%d=%d \n", args.A, args.B, reply.C)
		}
	}

	client.Close()
}

```

### Examples
There are some examples at [_examples](https://github.com/smallnest/rpcx/tree/master/_examples)
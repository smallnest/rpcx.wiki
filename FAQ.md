* [General](#general)
    - [What is rpcx?](#general_01)
    - [How does rpcx compare against other distributed RPC framework?](#general_02)
    - [Is rpcx a seperate running system or a middleware system?](#general_03)
    - [What dependencies does rpcx have?](#general_04)
    - [What is the performance impact of rpcx?](#general_05)
    - [What service discovery/register system is supported by the current rpcx?](#general_06)
    - [Does it have its dashboard ?](#general_07)
    - [Why can I not download some dependecies?](#general_08)

## General

### <a name="general_01"></a>What is rpcx
rpcx is a distributed RPC framework like Alibaba Dubbo and Weibo Motan. It is based on Go net/rpc and provides extra governance features.

### <a name="general_02"></a>How does rpcx compare against other distributed RPC framework


### <a name="general_03"></a>Is rpcx a seperate running system or a middleware system ?</h3>
No. it exists in the user's application. rpcx is a distributed RPC framework, it includes features of service management functions like service discovery, load balancing, and fault tolerance.

### <a name="general_04"></a>What dependencies does rpcx have?</h3>

### <a name="general_05"></a>What is the performance impact of rpcx?</h3>

### <a name="general_06"></a>What service discovery/register system is supported by the current rpcx?</h3>
the current rpcx supports etcd(v2, v3), zookeeper, consul etc.

### <a name="general_07"></a>Does it have its dashboard ?</h3>
Yes. rpcx has rpcx-ui to manage backend-service nodes.

### <a name="general_08"></a>Why can I not download some dependecies?</h3>
For users in China, google.com and some other websites can not be visited behind GFW. You can use `go get -u -v github.com/smallnest/rpcx/...` to get/update rpcx and it shows what deps can not be download. You can use VPN to download. For some deps such as  "golang.org/x/", you can found them in github.com/golang. You can `git clone` them


another solution is using "glide mirror": 
http://studygolang.com/articles/9278
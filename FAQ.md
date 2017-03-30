rpcx FAQ

* [General](#general)
    - [What is rpcx?](#general_01)
    - [How does rpcx compare against other distributed RPC framework?](#general_02)
    - [Is rpcx a seperate running system or a middleware system?](#general_03)
    - [What dependencies does rpcx have?](#general_04)
    - [What is the performance impact of rpcx?](#general_05)
    - [What service discovery/register system is supported by the current rpcx?](#general_06)
    - [Does it have its dashboard ?](#general_07)

<h2 id="general">General</h2>
<h3 id="general_01">What is rpcx?</h3>
rpcx is a distributed RPC framework like Alibaba Dubbo and Weibo Motan. It is based on Go net/rpc and provides extra governance features.

<h3 id="general_02">How does rpcx compare against other distributed RPC framework?</h3>


<h3 id="general_03">Is rpcx a seperate running system or a middleware system ?</h3>
No. it exists in the user's application. rpcx is a distributed RPC framework, it includes features of service management functions like service discovery, load balancing, and fault tolerance.

<h3 id="general_04">What dependencies does rpcx have?</h3>

<h3 id="general_05">What is the performance impact of rpcx?</h3>

<h3 id="general_06">What service discovery/register system is supported by the current rpcx?</h3>
the current rpcx supports etcd(v2, v3), zookeeper, consul etc.

<h3 id="general_07">Does it have its dashboard ?</h3>
Yes. rpcx has rpcx-ui to manage backend-service nodes.



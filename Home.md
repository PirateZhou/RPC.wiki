Welcome to the RPC wiki!
实现步骤

三个角色

* server 服务提供方
* registry 服务注册方(暂时没有实现)
* client 服务调用方


* server 服务提供方
> 接口以及实现类
> 实现一个publisher
> > publisher主要作用是建立socketServer，去监听某一个端口。
> > 接受socket消息
> > 解析整个socket消息
> > 通过反射调用方法
> > 将返回值发送会调用端

* client 服务调用方
> 服务调用方获取申明接口
> 获取接口实现类
> 获取的factory方法采用java动态代理机制，对方法进行代理
> 在代理的方法里面，封装rpcReqeust，序列化，并通过socket连接将方法名和参数发到服务端
> 通过接受服务端的返回，并反序列化，然后得到结果最终输出


* common 公用
> RPCRequest/RPCResponse用于rpc调用通信的载体
> HelloService接口，所有接口都需要能被访问

* Registry
> 没有实现，但是Registry用于服务注册，并且服务路由









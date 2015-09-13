# 1. define thrift IDL files.
mutiply.thrift

    namespace java com.bestree.thrift.demo.multiplyservice

    typedef i32 int

    struct Result
    {
      1:int result;
    }

    service MultiplyService
    {
      Result multiply(1:int a,2:int b),
    }

userService.thrift

    namespace java com.bestree.thrift.demo.userservice

    typedef i32 int

    struct User
    {
     1:int id;
     2:string name;
     3:int age;
    }

    service UserService
    {
      User add(1:int id),
    }

# 2.Use thrift.exe to generate the code 
    thrift --gen <language> <Thrift filename>

    thrift-0.9.2.exe --gen java D:\opensource\thrift_source\thrift\lib\java\userService.thrift

    thrift-0.9.2.exe --gen java D:\opensource\thrift_source\thrift\lib\java\mutiply.thrift
# 3.The test server:
    package com.bestree.thrift.demo.server;

    import com.bestree.thrift.demo.multiplyservice.MultiplyService;
    import com.bestree.thrift.demo.multiplyservice.MultiplyServiceImpl;
    import com.bestree.thrift.demo.userservice.UserService;
    import com.bestree.thrift.demo.userservice.UserServiceImpl;
    import org.apache.thrift.TMultiplexedProcessor;
    import org.apache.thrift.server.TServer;
    import org.apache.thrift.server.TThreadPoolServer;
    import org.apache.thrift.transport.TServerSocket;
    import org.apache.thrift.transport.TServerTransport;
    
    /**
     * Created by bestree007 on 2015/9/13.
     */
    public class MultiplexedServer
    {
        public static void main(String[] args)
        {
    
            try {
                int port = 9090;
                TMultiplexedProcessor processor = new TMultiplexedProcessor();
                TServerTransport t = new TServerSocket(port);
                TServer server = new TThreadPoolServer(new     TThreadPoolServer.Args(t).processor(processor));
                processor.registerProcessor("MultiplyService", new   MultiplyService.Processor<MultiplyService.Iface>(new MultiplyServiceImpl()));
                processor.registerProcessor("UserService", new  UserService.Processor<UserService.Iface>(new UserServiceImpl()));
    
                System.out.println("starting server port:" + port);
                server.serve();
    
            } catch (Exception e) {
                e.printStackTrace();
            }
    
        }
    }
# 4.The test client is:
    package com.bestree.thrift.demo.client;

    import com.bestree.thrift.demo.multiplyservice.MultiplyService;
    import com.bestree.thrift.demo.userservice.UserService;
    import org.apache.thrift.TException;
    import org.apache.thrift.protocol.TBinaryProtocol;
    import org.apache.thrift.protocol.TMultiplexedProtocol;
    import org.apache.thrift.transport.TSocket;
    
    /**
     * Created by bestree007 on 2015/9/13.
     */
    public class Client
    {
        public static void main(String[] args)
        {
            try {
                TSocket transport = new TSocket("localhost", 9090);
                transport.open();
                TBinaryProtocol protocol = new TBinaryProtocol(transport);
                TMultiplexedProtocol mp = new TMultiplexedProtocol(protocol, "UserService");
                UserService.Client userClient = new UserService.Client(mp);
                System.out.println(userClient.add(1011));
    
                TMultiplexedProtocol mp2 = new TMultiplexedProtocol(protocol, "MultiplyService");
                MultiplyService.Client multiplyClient = new MultiplyService.Client(mp2);
                System.out.println(multiplyClient.multiply(1, 3));
    
            } catch (TException e) {
                e.printStackTrace();
            }


        }
}

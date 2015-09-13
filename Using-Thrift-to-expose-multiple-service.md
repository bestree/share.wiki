# * First step
#   define thrift IDL files.
  1. mutiply.thrift
 
 `namespace java com.bestree.thrift.demo.multiplyservice`

`typedef i32 int`

`struct Result`
`{`
   `1:int result;`
`}`

`service MultiplyService`
`{`
   `Result multiply(1:int a,2:int b),`
`}`
2. userService.thrift
`namespace java com.bestree.thrift.demo.userservice`

`typedef i32 int`

`struct User`
`{`
   `1:int id;`
   `2:string name;`
   `3:int age;`
`}`

`service UserService`
`{`
   `User add(1:int id),`
`}`
# * Use thrift.exe to generate the code

thrift --gen <language> <Thrift filename>

thrift-0.9.2.exe --gen java D:\opensource\thrift_source\thrift\lib\java\userService.thrift

thrift-0.9.2.exe --gen java D:\opensource\thrift_source\thrift\lib\java\mutiply.thrift

*The server is:


* the client is:
`package com.bestree.thrift.demo.client;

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
`
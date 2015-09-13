* First step
  define thrift IDL files.
  1. mutiply.thrift
`namespace java com.bestree.thrift.demo.multiplyservice

typedef i32 int

struct Result
{
   1:int result;
}

service MultiplyService
{
   Result multiply(1:int a,2:int b),
}`
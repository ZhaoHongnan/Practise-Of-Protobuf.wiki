
***
## 一、介绍
Google Protocol Buffers(简称 Protobuf)是Google开发的混合语言数据标准，用于数据存储、数据序列化和RPC系统通讯协议，是与语言无关的可拓展的数据格式。是一种实现可序列化结构数据的可拓展高效的自动化机制，类似于xml，但是比起xml更轻量级，更快速，更简单。可以一次定义需要的结构数据，使用特定的代码生成器利用多种语言从不同的数据流中读写定义的结构数据。
## 二、Protobuf使用
### 定义message
* 在.proto文件中定义message类型(message type)，序列化结构数据。每个Protobuf message类型都是一个逻辑数据记录，包含一系列的名称和值的对 (name-value pairs)。例如定义一个表示人的结构数据如下：
   message Person {
      required string name = 1;
      required int32 id = 2;
optional string email = 3;
enum PhoneType{
MOBILE = 0;
HOME = 1;
WORK = 2;
}
message PhoneNumber {
required string number = 1;
optional PhoneType type = 2 [default = HOME];
}
repeated PhoneNumber phone = 4;
}

``
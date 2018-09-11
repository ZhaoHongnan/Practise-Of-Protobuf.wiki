写在前面：根据项目经验整理一些常遇到的功能实现，具体细节没有详细描述，如感兴趣或有疑问欢迎邮件讨论，如有需要我会继续补充。zhaohongnan1234@163.com
## 一、介绍
Google Protocol Buffers(简称 Protobuf)是Google开发的混合语言数据标准，用于数据存储、数据序列化和RPC系统通讯协议，是与语言无关的可拓展的数据格式。是一种实现可序列化结构数据的可拓展高效的自动化机制，类似于xml，但是比起xml更轻量级，更快速，更简单。可以一次定义需要的结构数据，使用特定的代码生成器利用多种语言从不同的数据流中读写定义的结构数据。
## 二、Protobuf使用
### 定义message
* 在.proto文件中定义message类型(message type)，序列化结构数据。每个Protobuf message类型都是一个逻辑数据记录，包含一系列的名称和值的对 (name-value pairs)。例如定义一个表示人的结构数据如下：
   _message Person {_
      _required string name = 1;_
      _required int32 id = 2;_
_optional string email = 3;_
_enum PhoneType{_
_MOBILE = 0;_
_HOME = 1;_
_WORK = 2;_
_}_
_message PhoneNumber {_
_required string number = 1;_
_optional PhoneType type = 2 [default = HOME];_
_}_
_repeated PhoneNumber phone = 4;_
_}_
* message定义中的每个field都有一个唯一数字标签（unique numbered tag），这些数字标签用于在二进制消息格式中标识field，换而言之在消息传递中传递的不是field的字段名字而是数字标签，因此一旦message定义使用后就不应该轻易修改，如果修改需要同时更新client端和server端。

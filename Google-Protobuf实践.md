写在前面：根据Google官方文档和自己开发经验介绍Protobuf2的使用方法，不足之处，讲解不清晰，或有疑问欢迎邮件讨论，如有需要我会继续修改补充。zhaohongnan1234@163.com
## 一、介绍
Google Protocol Buffers(简称 Protobuf)是Google开发的混合语言数据标准，用于数据存储、数据序列化和RPC系统通讯协议，是与语言无关的可拓展的数据格式。是一种实现可序列化结构数据的可拓展高效的自动化机制，类似于xml，但是比起xml更轻量级，更快速，更简单。可以一次定义需要的结构数据，使用特定的代码生成器利用多种语言从不同的数据流中读写定义的结构数据。
## 二、Protobuf2使用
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
* message定义中的每个field都有一个唯一数字标签（unique numbered tag），这些数字标签用于在二进制消息格式中标识field，换而言之在消息传递中传递的不是field的字段名字而是数字标签，因此一旦message定义使用后就不应该轻易修改，如果修改需要同时更新client端和server端。数字标签1到15编码仅占1byte，16到2047占2bytes。所以在开发中应该分配1到15给经常使用的field，另外可以保留这些标签给未来可能增加的经常使用的field也是一种推荐的做法。用户使用数字标签范围是1到536870911，但数字标签19000到19999是保留空间，用户不可以定义使用，并且message定义中数据标签不可以重复。
* message定义中field定义需要指定限定符，可选(optional)、需要(required)和重复(repeated)三种限定符。可选(optional)表示字段可以传入值也可以不传；需要(required)必须传入值;重复(repeated)传入多个值，相当于Java语言中的列表(list)。
* message定义中field类型包括数字类型(整型和浮点型)、布尔型、字符串类型、字节类型和自定义类型等。每种类型都有自己的默认值，string默认值是空字符，bool是false，数字类型是0等，这样就会引起另外的一个问题，当字段没有被设置值的时候会有一个默认值，而字段的值是具有意义的，也就是意味着在程序中我们必须接受每个值都有一个默认的行为。例如一个字段是长整形用户的id，假如在程序实现中不是每一位用户都必须有这个用户id，我们希望得到的结果是如果有用户id则设置，如果没有用户id则不设置，而不是没有用户id的情况下把id都设置为0。Protobuf在现实过程中考虑到了这一点，如果field被设置为默认值，那么这个默认值将不会被序列化传输。在Java中通过has方法可以判断field是否被赋值。
* 枚举类型定义如上文中的PhoneType定义，枚举field值是一组预先定义的值中的一个，与Java中的枚举一样。Proto3在枚举定义时必须匹配0作为其第一个元素（PhoneType中MOBILE = 0;）,这是因为proto2中第一个枚举是默认值，在proto3中为了兼容；另外有0值，我们可以使用0作为数字默认值。
* 使用其他message类型作为field类型，上文PhoneNumber就是自定义类型同时也是内部类型（在message内部定义的message），自定义PhoneNumber表示用户的电话号码。
* importing定义是引入依赖的其他proto定义文件，可以使得message定义中应用到其他proto定义的类型。
## 三、Protobuf用于不同数据库之间的自动数据匹配



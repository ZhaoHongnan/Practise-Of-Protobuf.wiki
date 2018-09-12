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
* 枚举类型定义如上文中的PhoneType定义，枚举field值是一组预先定义的值中的一个，与Java中的枚举一样。
* 使用其他message类型作为field类型，上文PhoneNumber就是自定义类型同时也是内部类型（在message内部定义的message），自定义PhoneNumber表示用户的电话号码。
* importing定义是引入依赖的其他proto定义文件，可以使得message定义中应用到其他proto定义的类型。
## 三、Protobuf Java中用于不同数据库之间的自动数据匹配
### 概述
笔者长期从事底层数据业务开发，涉及使用许多不同的数据库存储数据。在数据库选择上主要依据就是业务需要，例如，数据访问频繁且要求访问速度延迟小可以选择Redis，数据量大且数据字段稀疏选择HBase，大量数据查询创建索引可以用ElasticSearch等等。在实际项目开发中，可能多种数据需求融合在一起使用，同一份数据会存放在两种类型以上的数据库中。两种类型数据同步，数据结构不同，需要额外操作将一种数据库数据结构转换为另外一种数据库数据结构。手动编写代码解析两种数据库的数据结构，硬编码对应类型的转化相当费事，不易拓展，当有新的字段添加到数据结构中需要修改代码。使用Protobuf实现不同类型数据库数据结构的自动匹配。
### Protobuf中定义Options 
* 在.proto 文件中每个单独的声明都可以被多个options标注。Options不会改变声明的全部含义，但是可能在特定上下文中影响到声明的操作方式。在options中包括文件层(file-level)、消息层(message-level)和字段层(field- level)三种类型的options。
* 消息层(message-level)option定义需要继承MessageOptions，使用时option名字放在括号中表示其是拓展(extension)。
* 字段层(field-level)option定义与信息层类似，不过需要继承FieldOptions。
### 利用Protobuf Options携带数据库字段名称
* 自动匹配过程其实就是代码识别数据库信息和数据库数据字段组成新类型数据库数据结构。消息层(message-level)标示数据库信息，包括数据表等。字段层(field-level)标示数据库存储中每个字段，包括字段名，默认值等。
* 以Hbase和ES之间转化为例。ES写入新的数据需要type，index和相应的字段键值对map，利用message option携带type，index，在转化代码中解析出来；field option携带ES field的字段名，解析获取键值队放入map中。这样写入ES的条件就都已经具备，使用Java API写入即可。
### 具体实现伪代码
* 为了论述清晰，简化模型。假设Hbase存储音频记录具有五个字段分别是音频ID、逻辑删除字端、创建时间、最后更新时间和上传者ID。.proto文件定义如下，为了简单这里没有定义Options，在实际使用中需要Options 定义列的信息。message HbaseMsg {
    optional int64 id = 1;
    optional bool deleted = 2;
    optional int64 last_update_time = 3;
    optional int64 create_time = 4;
    optional int64 uploader_id = 5;
}
* 音频记录需要检索的字段是素材ID、逻辑删除字段和上传者ID。这三个字段会被存入到ES。此时ES数据结构定义的.proto文件如下：message IndexOptions {
    optional string index_name = 1;
    optional string index_default = 2;
}
extend google.protobuf.MessageOptions {
    optional string es_index_option = 51234;
    optional string es_type_option = 51235;
}
extend google.protobuf.FieldOptions {
    optional IndexOptions index_option = 50033;
}
message EsMsg {
    option (es_index_option) = "es_index";
    option (es_type_option) = "es_type";
    optional int64 id = 1 [(index_option).index_name = "id"];
    optional bool deleted = 2 [(index_option).index_name = "deleted", (index_option).index_default = "false", default = false];
    optional int64 uploader_id = 3 [(index_option).index_name = "uploader_id"];
}   
定义MessageOptions记录访问ES的索引(index)和类型(type);FieldOptions是通过message定义的多个option，包括字段名字和字段默认值。字段名字要与HbaseMsg字段定义的名字一致,系统是利用名字一一映射。
* 初始阶段要对ES的.proto文件进行解析，确定都有哪些字段需要写入ES中以及写入哪个ES中。利用ProtoBuf自带的函数就可以完成，下面是解析的代 码示例片段：
protected static Set<String> fieldSet = Sets.newHashSet();
protected static String index;
protected static String type;
protected static Map<String, Object> docMap;
static {
// 获取索引全部字段
List<Descriptors.Descriptor> list = MyProtoFile.getDescriptor().getMessageTypes();
docMap = Maps.newLinkedHashMap();
for (Descriptors.Descriptor descriptor : list) {
    for (Descriptors.FieldDescriptor field : descriptor.getFields()) {
        IndexOptions indexOption = field.getOptions().getExtension(MyProtoFile.indexOption);
        fieldSet.add(indexOption.getIndexName());
        if (!indexOption.getIndexDefault().isEmpty()){
           docMap.put(indexOption.getIndexName(), field.getDefaultValue());
        }
    }
}
DescriptorProtos.MessageOptions messageOptions = MyProtoFile.EsMsg.getDescriptor().getOptions();
index = messageOptions.getExtension(MyProtoFile.esIndexOption);
type = messageOptions.getExtension(MyProtoFile.esTypeOption);
}   
static代码块进行初始化，两重循环中fieldSet存放ES需要存储的字段名字，if条件语句判断字段是否存在默认值，如果有默认值就放在docMap中备用。最后三行提取的ES的索引和类型，之后访问ES会使用到。 
* 每次根据HBase同步需要字段赋值到ES的数据结构中，其他字段忽略。解析HBase字段名称与ES需要的字段名称比较，如果相同则匹配成功。代码示例如下所示：
Map<Descriptors.FieldDescriptor, Object> fieldMap = message.getAllFields();
for (Map.Entry<Descriptors.FieldDescriptor, Object> map : fieldMap.entrySet()) {
    if (esFieldSet.contains(map.getKey().getName())) {
      Object val = map.getValue();
      docMap.put(map.getKey().getName(), val);
    }
}    
for循环依次遍历每一个HBase存储的字段，如果是需要写入ES中的字段，放入docMap中，最终docMap中保存着所有ES需要写入的信息，再根据索引和 类型写入ES即可。
### 总结 
* Protobuf帮助我们简单的实现NoSql类型数据库字段增加时，仅仅在.proto文件中添加将要写入的字段即可，不需要修改代码。这在业务开发实践中是极有吸引力的，随着业务不断拓展，必然会有新的字段需要添加，这时在不同类型数据库中数据的转换自动完成，极大的减少了系统开发和维护成本。
* 本质上利用写入数据库的数据结构带有的字段名字等信息进行判断匹配，Protobuf为这种实现提供了便利，其本身已经封装了大量的函数方法供使用。同样地，如果一个系统中没有使用Protobuf作为数据格式，可以通过开发辅助工具类在访问数据库数据结构时增加必要的额外信息（例如字段名字等）实现自动匹配。
* 总体而言，Protobuf的引入简化了代码的开发量，程序具有更好的可拓展性。



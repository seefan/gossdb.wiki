
type Client  

type Client struct {
    ssdb.Client
    // contains filtered or unexported fields
}
可关闭连接

func Close  

func (this *Client) Close() {
关闭连接

func DbSize  

func (this *Client) DbSize() (re int, err error) {
查询数据库大小

返回 re，返回数据库的估计大小, 以字节为单位. 如果服务器开启了压缩, 返回压缩后的大小.
返回 err，执行的错误
func Del  

func (this *Client) Del(key string) error {
删除指定 key

key 要删除的 key
返回 err，执行的错误，操作成功返回 nil
func Exists  

func (this *Client) Exists(key string) (re bool, err error) {
查询指定 key 是否存在

key 要查询的 key
返回 re，如果当前 key 不存在返回 false
返回 err，执行的错误，操作成功返回 nil
func Expire  

func (this *Client) Expire(key string, ttl int) (re bool, err error) {
设置过期

key 要设置过期的 key
ttl 存活时间(秒)
返回 re，设置是否成功，如果当前 key 不存在返回 false
返回 err，执行的错误，操作成功返回 nil
func Get  

func (this *Client) Get(key string) (Value, error) {
获取指定 key 的值内容

key 键值
返回 一个 Value,可以方便的向其它类型转换
返回 一个可能的错误，操作成功返回 nil
func Hclear  

func (this *Client) Hclear(setName string) (err error) {
删除 hashmap 中的所有 key

setName hashmap 的名字
返回 err，执行的错误，操作成功返回 nil
func Hdel  

func (this *Client) Hdel(setName, key string) (err error) {
删除 hashmap 中的指定 key，不能通过返回值来判断被删除的 key 是否存在.

setName hashmap 的名字
key hashmap 的 key
返回 err，执行的错误
func Hexists  

func (this *Client) Hexists(setName, key string) (re bool, err error) {
判断指定的 key 是否存在于 hashmap 中.

setName hashmap 的名字
key hashmap 的 key
返回 re，如果当前 key 不存在返回 false
返回 err，执行的错误，操作成功返回 nil
func Hget  

func (this *Client) Hget(setName, key string) (value Value, err error) {
获取 hashmap 中指定 key 的值内容.

setName hashmap 的名字
key hashmap 的 key
返回 value key 的值
返回 err，执行的错误
func Hset  

func (this *Client) Hset(setName, key string, value interface{}) (err error) {
设置 hashmap 中指定 key 对应的值内容.

setName hashmap 的名字
key hashmap 的 key
value key 的值
返回 err，执行的错误
func Info  

func (this *Client) Info() (re []string, err error) {
返回服务器的信息.

返回 re，返回数据库的估计大小, 以字节为单位. 如果服务器开启了压缩, 返回压缩后的大小.
返回 err，执行的错误
func Qclear  

func (this *Client) Qclear(name string) (err error) {
清空一个队列.

name  队列的名字
返回 err，执行的错误，操作成功返回 nil
func Qpop  

func (this *Client) Qpop(name string, reverse ...bool) (v Value, err error) {
从队列首部弹出最后一个元素.

name 队列的名字
返回 v，返回一个元素，并在队列中删除 v；队列为空时返回空值
返回 err，执行的错误，操作成功返回 nil
func Qpop_back  

func (this *Client) Qpop_back(name string) (v Value, err error) {
从队列尾部弹出最后一个元素.

name 队列的名字
返回 v，返回一个元素，并在队列中删除 v；队列为空时返回空值
返回 err，执行的错误，操作成功返回 nil
func Qpop_front  

func (this *Client) Qpop_front(name string) (v Value, err error) {
从队列首部弹出最后一个元素.

name 队列的名字
返回 v，返回一个元素，并在队列中删除 v；队列为空时返回空值
返回 err，执行的错误，操作成功返回 nil
func Qpush  

func (this *Client) Qpush(name string, value ...interface{}) (size int64, err error) {
往队列的尾部添加一个或者多个元素

name  队列的名字
value  存贮的值，可以为多值.
返回 size，添加元素之后, 队列的长度
返回 err，执行的错误，操作成功返回 nil
func Qpush_back  

func (this *Client) Qpush_back(name string, value ...interface{}) (size int64, err error) {
往队列的尾部添加一个或者多个元素

name  队列的名字
value  存贮的值，可以为多值.
返回 size，添加元素之后, 队列的长度
返回 err，执行的错误，操作成功返回 nil
func Qpush_front  

func (this *Client) Qpush_front(name string, value ...interface{}) (size int64, err error) {
往队列的首部添加一个或者多个元素

name  队列的名字
value  存贮的值，可以为多值.
返回 size，添加元素之后, 队列的长度
返回 err，执行的错误，操作成功返回 nil
func Qrange  

func (this *Client) Qrange(name string, offset, limit int) (v []Value, err error) {
返回下标处于区域 [offset, offset + limit] 的元素.

name queue 的名字.
offset 整数, 从此下标处开始返回. 从 0 开始. 可以是负数, 表示从末尾算起.
limit 正整数, 最多返回这么多个元素.
返回 v，返回元素的数组，为空时返回 nil
返回 err，执行的错误，操作成功返回 nil
func Qsize  

func (this *Client) Qsize(name string) (size int64, err error) {
返回队列的长度.

name  队列的名字
返回 size，队列的长度；
返回 err，执行的错误，操作成功返回 nil
func Qslice  

func (this *Client) Qslice(name string, begin, end int) (v []Value, err error) {
返回下标处于区域 [begin, end] 的元素. begin 和 end 可以是负数

name queue 的名字.
begin 正整数, 从此下标处开始返回。从 0 开始。
end 整数, 结束下标。可以是负数, 表示返回所有。
返回 v，返回元素的数组，为空时返回 nil
返回 err，执行的错误，操作成功返回 nil
func Qtrim  

func (this *Client) Qtrim(name string, size int, reverse ...bool) (delSize int64, err error) {
从队列头部删除多个元素.

name queue 的名字.
size 最多从队列删除这么多个元素
reverse 可选，是否反向执行
返回 delSize，返回被删除的元素数量
返回 err，执行的错误，操作成功返回 nil
func Qtrim_back  

func (this *Client) Qtrim_back(name string, size int) (delSize int64, err error) {
从队列尾部删除多个元素.

name queue 的名字.
size 最多从队列删除这么多个元素
返回 v，返回元素的数组，为空时返回 nil
返回 err，执行的错误，操作成功返回 nil
func Qtrim_front  

func (this *Client) Qtrim_front(name string, size int) (delSize int64, err error) {
从队列头部删除多个元素.

name queue 的名字.
size 最多从队列删除这么多个元素
返回 v，返回元素的数组，为空时返回 nil
返回 err，执行的错误，操作成功返回 nil
func Set  

func (this *Client) Set(key string, val interface{}, ttl ...int) (err error) {
设置指定 key 的值内容

key 键值
val 存贮的 value 值,val只支持基本的类型，如果要支持复杂的类型，需要开启连接池的 Encoding 选项
ttl 可选，设置的过期时间，单位为秒
返回 err，可能的错误，操作成功返回 nil
type Config  

type Config struct {

    //ssdb的ip或主机名
    Host string
    // ssdb的端口
    Port int
    //获取连接超时时间，单位为秒，默认1分钟
    GetClientTimeout int
    //最大连接池个数，默认为10
    MaxPoolSize int
    //最小连接池数，默认为1
    MinPoolSize int
    //当连接池中的连接耗尽的时候一次同时获取的连接数。默认值: 3
    AcquireIncrement int
    //最大空闲时间，指定秒内未使用则连接被丢弃。若为0则永不丢弃。默认值: 0
    MaxIdleTime int
}
ssdb连接池的配置

type Connectors  

type Connectors struct {
    Size        int  //连接池大小
    ActiveCount int  //活动连接数
    Status      int  //状态 0：创建 1：正常 -1：关闭
    Encoding    bool //是否启动编码，启用后会对struct 进行 json 编码，以支持更多类型
    // contains filtered or unexported fields
}
连接池

func NewPool  

func NewPool(conf *Config) (*Connectors, error) {
根据配置初始化连接池

conf 连接池的初始化配置
默认值

GetClientTimeout int 获取连接超时时间，单位为秒，默认1分钟
MaxPoolSize int 最大连接池个数，默认为10
MinPoolSize int 最小连接池数，默认为1
AcquireIncrement int  当连接池中的连接耗尽的时候一次同时获取的连接数。默认值: 3
MaxIdleTime int 最大空闲时间，指定秒内未使用则连接被丢弃。若为0则永不丢弃。默认值: 0
func Close  

func (this *Connectors) Close() {
关闭连接池

func Contraction  

func (this *Connectors) Contraction(now time.Time) {
收缩连接池

now 当前的时间
func Info  

func (this *Connectors) Info() string {
状态信息

func NewClient  

func (this *Connectors) NewClient() (*Client, error) {
从连接池里获取一个新连接

返回 一个新连接
返回 可能的错误
type Value  

type Value string
扩展值，原始类型为 string

func As  

func (this Value) As(value interface{}) (err error) {
按json 转换指定类型

value 传入的指针
示例

var abc time.Time
v.As(&abc)
func Bool  

func (this Value) Bool() bool {
返回 bool 类型的值

func Byte  

func (this Value) Byte() byte {
返回 byte 类型的值

func Bytes  

func (this Value) Bytes() []byte {
返回 []byte 类型的值

func Duration  

func (this Value) Duration() time.Duration {
返回 time.Duration 类型的值

func Float32  

func (this Value) Float32() float32 {
返回 float32 类型的值

func Float64  

func (this Value) Float64() float64 {
返回 float64 类型的值

func Int  

func (this Value) Int() int {
返回 int 的值

func Int16  

func (this Value) Int16() int16 {
返回 int16 的值

func Int32  

func (this Value) Int32() int32 {
返回 int32 的值

func Int64  

func (this Value) Int64() int64 {
返回 int64 的值

func Int8  

func (this Value) Int8() int8 {
返回 int8 的值

func IsEmpty  

func (this Value) IsEmpty() bool {
判断是否为空

func String  

func (this Value) String() string {
返回 string 的值

func Time  

func (this Value) Time() time.Time {
返回 time.Time 类型的值

func UInt  

func (this Value) UInt() uint {
返回 uint 类型的值

func UInt16  

func (this Value) UInt16() uint16 {
返回 uint16 类型的值

func UInt32  

func (this Value) UInt32() uint32 {
返回 uint32 类型的值

func UInt64  

func (this Value) UInt64() uint64 {
返回 uint64 的值

func UInt8  

func (this Value) UInt8() uint8 {
返回 uint8 类型的值
# 制领卡机接口标准

## 概述

可以将制领卡模块看成是操作IC卡的系统，它由运送IC卡的小车和操作IC卡的功能设备组成。各种操作IC卡的功能设备之间是相对独立的。对于这个系统，可以划分为传输接口和功能接口。

所有耗时接口都定义为异步接口。异步接口分两部分，调用部分和响应部分，调用部分负责向系统发送命令指令，响应部分负责返回执行结果。

响应部分的事件消息格式统一为json字符串。声明形如：OnXXXX(BSTR msg).msg为json字符串，携带要返回的数据。

**错误严重程度分级：**

**为方便错误处理，对接口返回的错误进行严重程度分级。所有的错误都会附带错误级别参数。**

**分级定义如下：**

| **级别码** | **定义** | **说明** |
| --- | --- | --- |
| **0** | **无错误** | **正常运行** |
| **1** | 紧急故障 | **可能会引起客户损失的错误。例如：转印模式的证卡打印机打印时夹卡，可能会导致卡片融化，损坏打印头。应该提醒客户立即处理。** |
| **2** | 硬件故障 | **设备模块无法使用的，需要用户人工处理或者协助售后处理的问题，包括断电重启，设备复位，协助确定设备是否损坏等操作。** |
| **3** | 错误 | **普通错误，软件层可以处理的问题。** |
| **4** | 警告 | **设备警告信息，设备还能正常运行** |

## 通用错误码

| 错误级别 | 错误码 | 说明 | 问题 |
| --- | --- | --- | --- |
| 2 | -1 | 设备打开失败 |   |
| 2 | -2 | 设备端口被占用 |   |
|   |   |   |   |

## 传输接口

### 发卡箱到小车

#### InboxToCar

##### 接口声明

BSTR InboxToCar（）

##### 功能

遍历发卡箱，找到一个不为空的发卡箱，取出一张卡送到小车中。

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnInboxToCar(BSTR msg)

##### 功能

发卡箱到小车执行结果

##### 参数

###### Msg

{

&quot;level&quot;:0,

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

| level | code | 说明 | 可能的问题 |
| --- | --- | --- | --- |
| 2 | -1 | 打开设备失败 |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |

##### 备注

### 小车到卡库

#### CarToRepo

##### 接口声明

BSTR CarToRepo()

##### 功能

小车将卡片送入卡库，然后通过通知事件返回卡片存放在卡库中的位置

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToRepo(BSTR msg)

##### 功能

如果卡片入库成功，返回卡片存放在卡库中的位置

##### 参数

msg

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;,

&quot;location&quot;:10

}

| 参数 | 说明 |
| --- | --- |
| location | 位置编号 |

##### 备注

### 卡库到小车

#### RepoToCar

##### 接口声明

BSTR RepoToCar(int location)

##### 功能

##### 参数

| 参数 | 说明 |
| --- | --- |
| Location | 卡片位置编号 |

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnRepoToCar(BSTR msg)

##### 功能

##### 参数

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

##### 备注

### 小车到出卡箱

#### CarToOutbox

##### 接口声明

BSTR CarToOutbox(int id)

##### 功能

出卡箱从功能上可以分为清卡箱和回收箱，每一种可以是1个也可以是多个，可以是共用也可以是厂家已经定义好了。这里统一使用编号来操作，编号根据具体的设备来定义。

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToOutbox(BSTR msg)

##### 功能

##### 参数

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

##### 备注

### 小车到证卡打印机

#### CarToCardPrinter

##### 接口声明

BSTR CarToCardPrinter(int port)

##### 功能

证卡打印机可能有多个卡口

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToCardPrinter(BSTR msg)

##### 功能

##### 参数

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

##### 备注

### 证卡打印机到小车

#### CardPrinterToCar

##### 接口声明

BSTR CardPrinterToCar(int port)

##### 功能

证卡打印机到小车有两种情况需要处理，1：卡片总是从某一个卡口出。2. 卡片正常打印自动从好卡口出，失败需要从错卡口出。

对于情况2，可以让小车停留在好卡口位置，出错后需要出卡，再移到错卡口。

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCardPrinterToCar(BSTR msg)

##### 功能

##### 参数

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

##### 备注

### 读卡器到小车

#### ReaderToCar

##### 接口声明

BSTR ReaderToCar(int readerId)

##### 功能

支持多个读卡器的情况。通过读卡器编号来操作指定读卡器出卡到小车。

##### 参数

| 参数 | 说明 |
| --- | --- |
| readerId | 读卡器id |

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnReaderToCar(BSTR msg)

##### 功能

##### 参数

{

&quot;code&quot;:0，

&quot;msg&quot;:&quot;成功&quot;

}

##### 备注

### 小车到读卡器

#### CarToReader

##### 接口声明

BSTR CarToReader(int readerId)

##### 功能

支持存在多个读卡器的情况。根据定义的读卡器编号来操作运送到指定读卡器。

##### 参数

| 参数 | 说明 |
| --- | --- |
| readerId | 读卡器id |

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToReader(BSTR msg)

##### 功能

##### 参数

##### 备注

### 小车到OCR

#### CarToOCR

##### 接口声明

BSTR CarToOCR()

##### 功能

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToOCR(BSTR msg)

##### 功能

##### 参数

##### 备注

### OCR到小车

#### OCRToCar

##### 接口声明

BSTR OCRToCar()

##### 功能

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnOCRToCar(BSTR msg)

##### 功能

##### 参数

##### 备注

### 凸印机到小车

#### EmbossToCar

##### 接口声明

BSTR EmbossToCar()

##### 功能

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnEmbossToCar(BSTR msg)

##### 功能

##### 参数

##### 备注

### 小车到凸印机

#### CarToEmboss

##### 接口声明

BSTR CarToEmboss()

##### 功能

##### 参数

##### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

##### 备注

#### 通知事件

##### **接口声明**

OnCarToEmboss(BSTR msg)

##### 功能

##### 参数

##### 备注

## 常用功能接口

### 整机

#### 打开设备

##### Open

###### 接口声明

BSTR Open ()

###### 功能

打开制领卡模块中的所有设备。此接口包含配置参数，需要在配置文件中配置哪些设备需要启用。

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
|   |   |   |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnOpen (BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:-1,

 &quot;level&quot;:2,

 &quot;msg&quot;:&quot;部分设备打开失败&quot;,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| detail | 各个出错设备的详细信息 |

**detail**

| **参数** | **说明** |
| --- | --- |
| dev | **设备名** |
| code | **错误码** |
| msg | **错误信息** |

###### 返回码

| 值 | 级别 | 说明 |
| --- | --- | --- |
|   |   | 加载配置出错 |
|   |   | 打开端口出错 |

###### 备注

#### 关闭设备

##### Close

###### 接口声明

BSTR Close()

###### 功能

关闭领卡模块中的所有设备

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
|   |   |   |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnClose (BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:-1,

 &quot;msg&quot;:&quot;部分设备关闭失败&quot;,

 &quot;detail&quot;: [{&quot;dev&quot;:&quot;读卡器&quot;，&quot;code&quot;:&quot;-1&quot;, &quot;msg&quot;:&quot;端口被占用&quot;}，

  {&quot;dev&quot;:&quot;证卡打印机&quot;，&quot;code&quot;:&quot;-2&quot;, &quot;msg&quot;:&quot;找不到设备&quot;}，

]

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| detail | 各个出错设备的详细信息 |

**detail**

| **参数** | **说明** |
| --- | --- |
| dev | **设备名** |
| code | **错误码** |
| msg | **错误信息** |

###### 返回码

| 值 | 说明 |
| --- | --- |
|   |   |

###### 备注

#### 复位

##### Reset

###### 接口声明

BSTR Reset(int type)

###### 功能

整个领卡模块复位，包含领卡模块内的所有设备

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| type |   | 复位类型，暂时保留，请填0 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnReset (BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:-1,

 &quot;msg&quot;:&quot;部分设备复位失败&quot;,

 &quot;detail&quot;: [{&quot;dev&quot;:&quot;读卡器&quot;，&quot;code&quot;:&quot;-1&quot;, &quot;msg&quot;:&quot;端口被占用&quot;}，

  {&quot;dev&quot;:&quot;证卡打印机&quot;，&quot;code&quot;:&quot;-2&quot;, &quot;msg&quot;:&quot;找不到设备&quot;}，

]

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| detail | 各个出错设备的详细信息 |

**detail**

| **参数** | **说明** |
| --- | --- |
| dev | **设备名** |
| code | **错误码** |
| msg | **错误信息** |

###### 备注

### 运输小车

#### 状态

##### CarStatus

###### 接口声明

BSTR CarStatus()

###### 功能

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnCarStatus(BSTR msg)

###### 功能

###### 参数

msg

{

 &quot;code&quot;:0，

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;level&quot;:0,

 &quot;hasCard&quot;:false,

}

| 参数 | 说明 |
| --- | --- |
| hasCard | 小车内是否有卡 |
| level | 错误级别 |

###### 备注



### 发卡箱

#### 状态

##### InboxStatus

###### 接口声明

BSTR InboxStatus()

###### 功能

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
|   |   |   |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnInboxStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;level&quot;:2,

 boxstats:[

  {id:0, stat:0},

{id:1, stat:3},

],

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| level | 错误级别 |
| boxstats | 各个卡箱状态数组 |

**Boxstat**

| **参数** | **说明** | **取值** |
| --- | --- | --- |
| **id** | **卡箱编号** | |
| **stat** | **卡箱状态** | **0：无卡，**** 1：卡少， ****2：卡足，**** 3：未放置， ****4：N/A** |

###### 返回码

| 值 | 说明 |
| --- | --- |
|   |   |

###### 备注

### 卡库

#### 状态

##### RepoStatus

###### 接口声明

BSTR RepoStatus()

###### 功能

报告卡库功能是否正常

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnRepoStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0，

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;level&quot;:0,

 &quot;isFull&quot;:false,

}

| 参数 | 说明 |
| --- | --- |
| isValid | 是否可用 |
| level | 错误级别 |
| isFull | 卡库是否满 |

###### 备注

#### 已使用容量

##### RepoUsedNum

###### 接口声明

BSTR RepoUsedNum()

###### 功能

卡库中卡槽已经使用的数量

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnRepoUsedNum(BSTR msg)

###### 功能

返回卡库中已使用的卡槽数量

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;num&quot;:10,

}

| 参数 | 说明 |
| --- | --- |
| num | 返回卡库中已使用的卡槽数量 |

###### 备注

#### 已使用的卡槽

##### RepoUsedSlots

###### 接口声明

BSTR RepoUsedSlots()

###### 功能

获取卡库已使用卡槽的卡槽号

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnRepoUsedSlots(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;slots&quot;:[1, 2, 3]

}

| 参数 | 说明 |
| --- | --- |
| slots | 已使用的卡槽号数组 |

###### 备注

### 出卡箱

出卡箱根据功能分，可以分为清卡箱和废卡箱。每一种可能是1个也可以是多个，可能是废卡箱和清卡箱共用也可以是厂家指定。为统一处理，根据具体设备情况，对出卡箱进行编号，统一使用标号来处理出卡箱。

#### 状态

##### OutboxStatus

###### 接口声明

BSTR OutboxStatus()

###### 功能

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnOutboxStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;level&quot;:0,

 boxstats:[

  {id:0, stat:0},

{id:1, stat:3},

],

}

| 参数 | 说明 |
| --- | --- |
| level | 错误级别 |
| boxstats | 各个卡箱状态数组 |

**Boxstats**

| **参数** | **说明** | **取值** |
| --- | --- | --- |
| **id** | **卡箱编号** | |
| **stat** | **卡箱状态** | **0：未满，**** 1：未满， ****2：满，**** 3：未放置，** |

###### 备注

### 证卡打印机

#### 状态

##### CardPrinterStatus

###### 接口声明

BSTR CardPrinterStatus()

###### 功能

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnCardPrinterStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;isValid&quot;:true,

 &quot;ribbonShortage&quot;:true,

 &quot;hasCard&quot;:false,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| ribbonShortage | 色带不足 |
| hasCard | 内部有卡 |

###### 备注

#### 读卡，写卡，打印

参照证卡打印机二代控件

### 读卡器

#### 状态

##### ReaderStatus

###### 接口声明

BSTR ReaderStatus(int id)

###### 功能

读卡器状态。存在多个读卡器的情况，所以需要读卡器id.

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnReaderStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;level&quot;:0,

 &quot;hasCard&quot;:false,

 &quot;cardPosit&quot;:0,

}

| 参数 | 说明 |
| --- | --- |
| hasCard | 读卡器内是否有卡 |
| level | 错误级别 |
| hasCard | 是否有卡 |
| cardPosit | 卡片位置。0： 未知。1：卡口。2：IC位。3:非接触位 |

###### 备注

#### 进卡

##### ReaderCardIn

###### 接口声明

BSTR ReaderCardIn(int readerId, int timeout)

###### 功能

等待用户将卡塞到进卡口，读卡器自动从进卡口吸卡到读卡器内部.

存在多个读卡器的情况，所以需要读卡器id.

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| timeout | Int | 等待用户将卡塞到进卡口的时间，单位秒 |
| readerId | int | 读卡器编号 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnReaderCardIn(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |

###### 返回码

| 值 | 说明 |
| --- | --- |
| 0 | 进卡成功 |
| 1 | 超时错误 |

###### 备注

#### 出卡

##### ReaderCardOut

###### 接口声明

BSTR ReaderCardOut(int readerId, int timeout)

###### 功能

读卡器将卡送到卡口，等待用户领取。可以设置超时未领取时间，超时后吸卡到读卡器内部。

存在多个读卡器的情况，所以需要传入读卡器编号。

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| timeout | int | 等待用户取卡时间，超时后自动吸卡到读卡器内部。单位秒。0：表示关闭超时回收功能 |
| readerId | int | 读卡器编号。只有一个读卡器时填0 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnReaderCardOut(BSTR msg)

###### 功能

报告用户取卡结果，可以是取走，可以是超时回收到读卡器内部。

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |

###### 返回码

| 值 | 说明 |
| --- | --- |
| 0 | 成功取走 |
| 1 | 超时回收。卡片回收到读卡器内部 |

###### 备注

#### 读社保信息

##### ReaderReadSSInfo

###### 接口声明

BSTR ReaderReadSSInfo(int readerId, int zone)

###### 功能

读取基本社保信息，返回的信息包含：。1代卡2代卡可以直接读，3代卡需要连接加密机或者psam卡。所以配置文件里需要配置psam卡和加密机相关信息。如果是加密机，需要针对当地的加密平台进行开发。

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| zone | int | 发卡地地区编号，用于处理非标准卡。
1. 0：表示标准卡。
2. 非0：表示发卡地市非标准卡。
3. 查看支持的非标准卡，查看备注1。
 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

1. 支持的地区

| 地区 | zone参数值 |
| --- | --- |
| 0 | 标准卡 |

##### 通知事件

###### 接口声明

OnReaderReadSSInfo(BSTR msg)

###### 功能

报告读卡信息

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;ssInfo&quot;:{

  &quot;name&quot;:&quot;周星驰&quot;,

  &quot;sex&quot;：&quot;男&quot;,

}

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| ssInfo | 社保卡基本信息。详细见社保字段对照表 |

###### 社保字段对照表

| 参数 | 信息 |
| --- | --- |
| name | 姓名 |
| sex | 性别 |
| idnum | 身份证号码 |
| ssno | 社保卡号 |
| fkrq | 发卡日期 |
| yxrq | 有效日期 |
| ksbm | 卡识别码 |
| random | 随机数 |

###### 备注

#### 读银行卡号

##### ReaderReadBKNum

###### 接口声明

BSTR ReaderReadBKNum(int readerId)

###### 功能

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnReaderReadBKNum(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;bknum&quot;:&quot;66666666666&quot;

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| bknum | 银行卡号 |

###### 备注

### OCR

#### 状态

##### OCRStatus

###### 接口声明

BSTR OCRStatus()

###### 功能

###### 参数

###### 返回

###### 备注

##### 通知事件

###### 接口声明

OnOCRStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

&quot;hasCard&quot;:false,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| hasCard | 是否有卡 |

###### 备注

#### 扫描IC卡照片

##### OCRScan

###### 接口声明

BSTR OCRScan(BSTR type)

###### 功能

扫描IC卡，得到IC照片的BASE64码

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| type | 字符串 | 扫描类型。front:扫描正面 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnOCRScan(BSTR msg)

###### 功能

返回扫描的照片

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

 &quot;front&quot;:&quot;\*\*\*\*BASE64码\*\*\*&quot;,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| front | 正面照片的base64码 |

###### 返回码

| 值 | 说明 |
| --- | --- |
|   |   |

###### 备注

### 凸印机

#### 状态

##### EmbossStatus

###### 接口声明

BSTR EmbossStatus()

###### 功能

###### 参数

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnEmbossStatus(BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

&quot;ribbonShortage&quot;:true,

 &quot;hasCard&quot;:false,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |
| ribbonShortage | 色带是否不足 |
| hasCard | 设备内部是否有卡 |

###### 备注

#### 打印凸码和烫色

##### EmbossPrint

###### 接口声明

BSTR EmbossPrint (BSTR text, int type)

###### 功能

打印凸码，凹码和烫色

###### 参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| text | 字符串 | 打印的数据和格式 |
| type | Int | 打印方式。0: 不烫色1：烫金2：烫银 |

###### 返回

成功: &quot;0|0|成功&quot;

失败: &quot;错误级别|错误码|错误信息&quot;

###### 备注

##### 通知事件

###### 接口声明

OnEmbossPrint (BSTR msg)

###### 功能

###### 参数

{

 &quot;code&quot;:0,

 &quot;msg&quot;:&quot;成功&quot;,

}

| 参数 | 说明 |
| --- | --- |
| code | 返回码 |

###### 返回码

| 值 | 说明 |
| --- | --- |
|   |   |

###### 备注
# 示例代码使用说明

完整跑通本示例需要购买若干阿里云的服务。
建议先在阿里云账号里充值40元。
事先选定一个地区，该地区必须有函数服务，建议杭州。
以下所有服务都在该地区下开通。

## 数据路径

### 表格存储

费用：无。
表格存储支持按量付费，无需预付费用。
另外表格存储支持相当大的免费额度，正常使用本示例不会产生费用。

在[表格存储控制台](https://ots.console.aliyun.com/)上开通一个测试用实例，记下*实例名*以及*公网访问地址*、*私网访问地址*。

### 日志服务

费用：无。
日志服务同样有免费额度，正常使用本示例不会产生费用。

在[日志服务控制台](https://sls.console.aliyun.com)上开通一个project和一个logstore，并租用一个shard。
记下*project*和*logstore*的名字。

### 访问控制

费用：无。
访问控制不收费。

在[访问控制控制台](https://ram.console.aliyun.com/)上新建一个角色，授权给函数计算服务，授权策略里加入`AliyunFCInvocationAccess`, `AliyunLogFullAccess`, `AliyunOTSReadOnlyAccess`, `AliyunOTSWriteOnlyAccess`四个授权。
记下*角色名*。

### 函数计算

费用：无。
函数服务同样有免费额度，正常使用本示例不会产生费用。

在[函数服务控制台](https://fc.console.aliyun.com)上新建一个服务。
在服务详情页找到“高级配置”，填入日志服务*project*和*logstore*，以及访问控制*角色名*。
记下*服务名*。

根据[服务入口](https://help.aliyun.com/document_detail/52984.html)的规则取得*公网服务地址*以及*内网服务地址*，并记下。

### 代码上传及试跑

1. 下载代码并记下*代码目录的绝对路径*
1. 构建编译环境。
   我们建议使用[docker](https://www.docker.com/)容器来编译本示例，这样可以规避系统环境的不一致。
   读者若对自己的系统比较熟悉也可以参考`dockerfile/Dockerfile`自行安装示例所依赖的程序。
   后面的解说都以使用容器为前提。
   自行安装程序的读者请自行裁剪、调整命令。
   1. 构建镜像。在`dockerfile/`目录下执行
      ```
      $ sudo docker build -t delivery .
      ```
   1. 进入容器。在任意目录执行
      ```
      $ sudo docker run -it -v $ROOT:/opt/demo delivery /bin/bash
      ```
      其中`$ROOT`需换成代码目录的绝对路径。
   1. 配置函数计算命令行工具。在容器内执行
      ```
      # /fcli
      ```
      其中endpoint填入*函数计算endpoint*。
   1. 配置生产函数。以任意编辑器打开代码目录下`src/common/cfg.py`，
      在`OTS_ENDPOINT`填入表格存储*内网访问地址*，
      在`OTS_INSTANCE`填入表格存储*实例名*，
      在`FC_ENDPOINT`填入函数计算*内网服务地址*，
      在`FC_SERVICE`填入函数计算*服务名*。
   1. 编译代码以及上传。在容器内执行
      ```
      # cd /opt/demo; scons
      ```
   1. 准备示例环境变量。在容器内执行
      ```
      # export OTS_ENDPOINT=$OTS_ENDPOINT
      # export OTS_INSTANCE=$OTS_INSTANCE
      # export ACCESS_KEY_ID=$ACCESS_KEY_ID
      # export ACCESS_KEY_SECRET=$ACCESS_KEY_SECRET
      ```
      将其中`$OTS_ENDPOINT`, `$OTS_INSTANCE`, `$ACCESS_KEY_ID`, `$ACCESS_KEY_SECRET`分别替换成*表格存储公网访问地址*、*表格存储实例名*、阿里云账号的*access-key id*和*access-key secret*。
   1. 准备表格存储上的表。在容器内执行
      ```
      # /opt/demo/build/debug/tools/Prepare
      ```
1. 在[表格存储控制台](https://ots.console.aliyun.com/)创建一个函数计算的触发器。
1. 灌入测试数据。在容器中执行
   ```
   # TPS=1 /opt/demo/build/debug/tools/DataFaker
   ```
至此，数据路径构建完成。
读者可以从日志服务*project*和*logstore*内查询到`transformer`, `accumulator`和`flywireUpdater`三个函数产生的日志，
也可以从表格存储的表监控上看到对`Logbook`, `PackageInfo`, `Flywire`和`Bubble`四张表的写入。

请保持`DataFaker`处在运行状态。

## 展示路径
### API网关
### DataV

## 服务关闭

1. 停止`DataFaker`。
1. 释放DataV。
1. 释放API网关。
1. 在[表格存储控制台](https://ots.console.aliyun.com/)上，解除`Logbook`表下的触发器。
1. 在[函数服务控制台](https://fc.console.aliyun.com)上，删除函数计算示例所用的服务以及其下所有的函数。
1. 在[表格存储控制台](https://ots.console.aliyun.com/)上，删除示例所用的实例以及其下所有的表。
1. 在[日志服务控制台](https://sls.console.aliyun.com)上，删除示例所用的project与logstore。
1. 在[访问控制控制台](https://ram.console.aliyun.com/)上，删除示例所用的授权。

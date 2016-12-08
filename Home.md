
统计数据只统计当天的数据，统计值按照map的格式存储在Redis中。  
中继实时统计按企业，热线号码，小时进行统计。  

redis中的Key格式：cti-link-data-collect.statistic.hotline.{enterpriseId}.{hotline}.{hourKey}     
如：cti-link-data-collect.statistic.hotline.6000001.01087120766.2016110213

| 统计项|Hash Key| 说明 |
|------|------|------|
|总来电数|ib_total_count||
|固话来电数|ib_tel_landline_count||
|手机来电数|ib_tel_mobile_count||
|进入IVR数|ib_ivr_count||
|直转电话/分机数|ib_direct_tel_count||
|直转队列|ib_direct_queue_count||
|直转座席|ib_direct_cno_count||
|系统未接听数|ib_system_no_answer_count||
|VIP呼入数|ib_vip_count||
|黑名单来电数|ib_restrict_count||
|进入队列来电数|ib_queue_count||
|人工接听数|ib_answered_count||
|非人工接听数|ib_unanswered_count||
|总时长|ib_total_time|平均时长=总时长/总来电数|
|总通话时长|ib_total_bridge_time||
|最大通话时长|ib_max_bridge_time||
|最小通话时长|ib_min_bridge_time||
|地区统计|area_code_%s_ib_total_count|如：<br/>统计北京地区来电量，Hash Key为:area_code_010_ib_total_count|


POST  
Content-Type: application/json; charset=utf-8

##目录
[1.呼入监控统计](#1呼入监控统计)  

##1.呼入监控统计
* URL格式：   
http://api.cti-link-data.com/


* 输入参数：    

| 字段            |可选      |描述          |
| ------------- |------|-------|
|enterpriseId|必选|企业编号|
|hotline |必选|热线号码|
|hourKey |必选|时间关键字|
    输入示例：    
    {
        "enterpriseId": "6000001", 
        "hotline": "01087120766",
        "hourKey": "2016110213"
    }

* 返回
JSON格式数据：    

| 参数        |说明          |
| ------------- |------|
|result  |0成功, -1失败 |
|description       | result描述 |
|data|返回数据json格式|

data定义：    

| 字段            |  可选   |   描述          |
| ------------- |---------|-------------------------|
|ib_total_count|必选 |总来电数|
|ib_tel_landline_count|必选|固话来电数|
|ib_tel_mobile_count|必选|手机来电数|
|ib_ivr_count|必选|进入IVR数|
|ib_direct_tel_count|必选|直转电话/分机数|
|ib_direct_queue_count|必选|直转队列|
|ib_direct_cno_count|必选|直转座席|
|ib_system_no_answer_count|必选|系统未接听数|
|ib_vip_count|必选|VIP呼入数|
|ib_restrict_count|必选|黑名单来电数|
|ib_queue_count|必选|进入队列来电数|
|ib_answered_count|必选|人工接听数|
|ib_unanswered_count|必选|非人工接听数|
|ib_total_time|必选|总时长|
|ib_total_bridge_time|必选|总通话时长|
|ib_max_bridge_time|必选|最大通话时长|
|ib_min_bridge_time|必选|最小通话时长|
|area_code_%s_ib_total_count|必选|地区统计，如：<br/>统计北京地区来电量，Hash Key为:area_code_010_ib_total_count|


| 字段          |可选      |描述|
| -------------|------|-------|
|name|必选|tcc-conf用户姓名|
|ib_total_count|必选 |总来电数|
|ib_tel_landline_count|必选|固话来电数|
|ib_tel_mobile_count|必选|手机来电数|
|ib_ivr_count|必选|进入IVR数|
|ib_direct_tel_count|必选|直转电话/分机数|
|ib_direct_queue_count|必选|直转队列|
|ib_direct_cno_count|必选|直转座席|
|ib_system_no_answer_count|必选|系统未接听数|
|ib_vip_count|必选|VIP呼入数|
|ib_restrict_count|必选|黑名单来电数|
|ib_queue_count|必选|进入队列来电数|
|ib_answered_count|必选|人工接听数|
|ib_unanswered_count|必选|非人工接听数|
|ib_total_time|必选|总时长|
|ib_total_bridge_time|必选|总通话时长|
|ib_max_bridge_time|必选|最大通话时长|
|ib_min_bridge_time|必选|最小通话时长|
|area_code_%s_ib_total_count|必选|地区统计，如：<br/>统计北京地区来电量，  Hash Key为:area_code_010_ib_total_count|



    返回示例：  
    {
        "result": 0, 
        "description": "成功",
        "data": {
            "ib_total_count": 1100,
            "ib_tel_landline_count": 500,
            "ib_tel_mobile_count": 600,
            "ib_ivr_count": 200,
            "ib_direct_tel_count": 300,
            "ib_direct_queue_count": 5,
            "ib_direct_cno_count": 15,
            "ib_system_no_answer_count": 35,
            "ib_vip_count": 150,
            "iib_restrict_count": 150,
            "ib_queue_count": 150,
            "ib_answered_count": 450,
            "ib_unanswered_count": 450,
            "ib_total_time": 13450,
            "ib_total_bridge_time": 12357,
            "ib_max_bridge_time": 123,
            "ib_min_bridge_time": 3,
            "area_code_010_ib_total_count": 345
        }
    } 


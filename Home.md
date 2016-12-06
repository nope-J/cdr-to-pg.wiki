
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


| 统计项|Hash Key| 说明 |
|------|------|------|

POST  
Content-Type: application/json; charset=utf-8

##目录
[1.呼入通话记录](#1呼入通话记录)  
[2.呼入详细通话记录](#2%E5%91%BC%E5%85%A5%E8%AF%A6%E7%BB%86%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95)  
[3.外呼先呼座席侧通话记录](#3%E5%A4%96%E5%91%BC%E5%85%88%E5%91%BC%E5%BA%A7%E5%B8%AD%E4%BE%A7%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)  
[4.外呼先呼座席侧详细通话记录](#4%E5%A4%96%E5%91%BC%E5%85%88%E5%91%BC%E5%BA%A7%E5%B8%AD%E4%BE%A7%E8%AF%A6%E7%BB%86%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)  
[5.外呼先呼客户侧通话记录](#5%E5%A4%96%E5%91%BC%E5%85%88%E5%91%BC%E5%AE%A2%E6%88%B7%E4%BE%A7%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)  
[6.外呼先呼客户侧详细通话记录](#6%E5%A4%96%E5%91%BC%E5%85%88%E5%91%BC%E5%AE%A2%E6%88%B7%E4%BE%A7%E8%AF%A6%E7%BB%86%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%E6%9F%A5%E8%AF%A2)  
[7.获取通话录音地址](#7获取通话录音地址)  
[8.获取分线录音合并地址](#8获取分线录音合并地址) 

##1.呼入通话记录
* URL格式：   
根据uniqueId查询：
http://api.cti-link-data.com/interface/v1/cdrIb/get  
根据时间查询：
http://api.cti-link-data.com/interface/v1/cdrIb/query/hour


* 输入参数：    
* 1. 按照通话唯一标识查询  

| 字段            |可选      |描述          |
| -------------  |------|-------|
|enterpriseId|必选|企业编号|
|uniqueId |必选|通话唯一标识|

    输入示例：    
    {
        "enterpriseId": "6000001", 
        "uniqueId": "sip-1-1470983656.0"
    }

* 2. 按照时间查询，查询开始时间后1个小时的记录   

| 字段            |可选      |描述          |
| -------------  |------|-------|
|enterpriseId|必选|企业编号|
|startTime |必选|查询的开始时间，时间戳|
|limit |可选|条数, 默认10条, 最大5000条|
|order |可选|0升序 1降序|

    输入示例：    
    {
        "enterpriseId": "6000001", 
        "startTime": 1466845022, 
        "limit": 100,
        "order": 1
    }

* 返回
JSON格式数据：    

| 参数        |说明          |
| ------------- |------|
|result  |0成功, -1失败 |
|description       | result描述 |
|data|返回数据json格式|

data定义：    

| 字段            |可选      |描述          |
| -------------  |------|-------|
|cdr_enterprise_id|必选|时间条件id|
|cdr_unique_id|必选|企业编号|
|cdr_main_unique_id|必选|时间条件名称|
|cdr_call_type|必选|时间类型，1:按星期 2:按特殊日期|
|cdr_start_time|可选|type=2时使用，特殊日期起始，格式2010-03-02。type=1时为空串|
|cdr_end_time|可选|type=2时使用，特殊日期结束，格式2010-03-02。type=1时为空串|
|dayOfWeek|可选|type=1时使用 星期几 2:一 3:二 4:三 5:四 6:五 7:六 1:日 字符串分隔 例如:1,2,3,4,5。type=2时为空|
|startTime|必选|开始时间 格式09:00|
|endTime|必选|结束时间 格式18:00|
|priority|必选|优先级从1开始，数字越小优先级越高|
|createTime|必选|创建时间|

    返回示例：  
    {
        "result": 0, 
        "description": "成功",
        "data": {
            "id": 1,
            "enterpriseId": "6000001", 
            "name": "上班时间", 
            "type": 1,
            "fromDay": "",
            "toDay": "",
            "dayOfWeek": "1,2,3,4,5",
            "startTime": "09:00",
            "endTime": "18:00",
            "priority": 1
            "createTime":"2015-10-02 09:10:10"
        }
    } 


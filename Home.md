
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

```
select call_params,
       replace(substr(call_params,
              regexp_instr(call_params,'vipcoupon_code==',1),
                     (regexp_instr(call_params,'","',1,1)-regexp_instr(call_params,'vipcoupon_code==',1,1))
                     ),  'vipcoupon_code==', '') from tb_shangfan_call_api_log
```
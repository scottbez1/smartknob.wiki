# Status of the Motor
This page is dedicated to get an overview about the Motors and their respective suitability for this Project mentioned in the Issue https://github.com/scottbez1/smartknob/issues/16.

# Reference
As mentioned in Post https://github.com/scottbez1/smartknob/issues/16#issuecomment-1080845501 here are the desired specs

- 32mm OD, 5.9mm ID
- 14 poles (7 pole-pairs)
- 12 slots
- U-V coil resistance of ~8 ohms
- essentially zero cogging torque (this is a very rare attribute from testing a bunch of small "gimbal" motors)
- according to original product listing, 3280RPM at 12V, or 273KV (this is untested, but does match the expectation for a gimbal motor to have a low KV rating)

# List of used abbreviation
Abbreviation | Description
---|---
ID| Inner Diameter
BLDC | Brushless Direct Current (Motor)


# Overview
>lastest post checked 25.06.2022 https://github.com/scottbez1/smartknob/issues/16#issuecomment-1166280057

|Last updated |	Status | Motor Name | Mentions | Note | Motor |
|---|---|---|---|---|---|
|14.03.2022|Out of Stock|12V 3215 272KV|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1067111445||https://de.aliexpress.com/item/4001356858801.html?gatewayAdapt=glo2deu|
|06.04.2022|Not investigated|Cubemars|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079658082; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1089705281|little cogging|https://store.cubemars.com/|
|27.03.2022|Not Suitable|Micro 3413 Modell|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079810381||https://www.aliexpress.com/item/1005003751799249.html|
|27.03.2022|Not Suitable|standard t-motor GB2208|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098|probably too thick|standard t-motor GB2208|
|27.03.2022|Not investigated|MiTooT/Flycat/whatEverRandomName 2805 motors|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098||https://de.aliexpress.com/item/32953126469.html|
|27.03.2022|Not investigated|2204 260KV / 2804 100KV / 2805 140KV Gimbal motor|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098||"Lidar" motor" https://de.aliexpress.com/item/1005004036821327.html|
|28.03.2022|Not Suitable|2804 140KV Brushless Gimbal Motor|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1080893204|too much cogging torque, poor internal construction||
|14.04.2022|Not Suitable|DC 20V-24V NdFeB PTZ Motor|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079811633; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1080893204; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099193642; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099310471; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099615174|too much cogging torque|https://de.aliexpress.com/item/1005001968864724.html|
|12.05.2022|Not Suitable|Flashhobby BGM2606-90T|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082392191; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1124537861|too much cogging|https://www.alibaba.com/product-detail/Flashhobby-GBM2606-90T-brushless-DC-motor_1600077006273.html?spm=a2700.galleryofferlist.normal_offer.d_title.5c6f2b85BJtKN2|
|30.03.2022|Not investigated|GBM2804H-100T|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082488956||GBM2804H-100T|
|30.03.2022|Not investigated|-|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082573279||https://www.aliexpress.com/item/10000203187344.html|
|30.03.2022|wait for sample pricing|GBM2606|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083560338|smaller ID||
|30.03.2022|wait for sample pricing|GBM2608 |https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083560338|taller||
|01.04.2022|might be unsuitable|Using HDD BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083959309; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085245092; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1123235674|need to modify shaft, usually low torque||
|31.03.2022|Not relevant|-|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085057893; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750|not relevant Link, likely the same seller of original Motor or a Reseller|https://www.lazada.sg/products/micro-mini-32mm-hollow-shaft-brushless-ptz-motor-aperture-6mm-for-small-uav-brushless-gimbal-motor-handheld-camera-gimbal-i2117859748-s11989139490.html?spm=a2o42.searchlist.list.33.68087f8fAZyb85&search=1|
|05.04.2022|Sample order placed|jdpowersky DC-3514C|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085137525; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086583700|Vendor replied already|http://www.jdpowersky.com/en/p-info.aspx?cid=1&id=46 OR Alibaba https://www.alibaba.com/product-detail/JD-power-DC-3514C-2804-hollow_60489120691.html?spm=a2700.shop_plgr.41413.37.95ae517fSFGbWm OR https://jdpowersky.en.alibaba.com/productgrouplist-803362553/Flat_outrunner_gimbal_Series.html?spm=a2700.shop_plgr.98.3|
|05.04.2022|Sample order placed|jdpowersky DC-3518C|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085137525; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086583700|Vendor replied already|http://www.jdpowersky.com/en/p-info.aspx?cid=1&id=49 OR https://jdpowersky.en.alibaba.com/productgrouplist-803362553/Flat_outrunner_gimbal_Series.html?spm=a2700.shop_plgr.98.3|
|01.04.2022|Investigating|PM3505 with encoder|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085208154; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750|Currently investigating|https://de.aliexpress.com/item/33027092449.html?gatewayAdapt=glo2deu|
|01.04.2022|Investigating|GBM2804R 2804 Gimbal Motor|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086243455||Power Motor GBM2804R 2804 Gimbal Motor with Aluminum case /Slipring /AS5048A Magnetic Encoder for camera stabilizer|
|02.04.2022|Not investigated|-|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086710111|customizable in Bulk|https://www.starselectron.com/se-bldc-e2804-ptz-motor-camera-motor/|
|20.04.2022|Not Suitable|thin gap frameless BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086920667; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1101823915; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1104478946|price per unit 1455 $, handmade|https://www.thingap.com/standard-products-slotless-frameless-brushless-bldc-high-torque-to-weight-ratio-large-through-hole-motor/|
|04.04.2022|may not be in Stock for long|32mm diameter BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086921100; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086934925; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1087022882; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091023188|can't be opened without damage, may deplete fast|https://www.aliexpress.com/item/1005003645403776.html|
|03.04.2022|Ordered, waiting for arrival|-|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086933211||https://gbr.grandado.com/products/micro-mini-32mm-hollow-shaft-brushless-ptz-motor-aperture-6mm-for-small-uav-brushless-gimbal-motor-handheld-camera-gimbal?gclid=CjwKCAjwi6WSBhA-EiwA6Niok49qBVjhUWv4ciKbsTjD6yXHCEdTRbQOHq_k5nJFHh707kAINS8joxoCepIQAvD_BwE&variant=UHJvZHVjdFZhcmlhbnQ6NjM0MjIxNzg|
|04.04.2022|Not investigated|CD drive Motor|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1087856199||https://www.aliexpress.com/item/1005002796883765.html|
|05.04.2022|Make to order|32mm diameter with hollow Shaft|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1088455179||https://www.aliexpress.com/item/1005001384349991.html|
|06.04.2022|Requested seller|12V Hollow Shaft Brushless Gimbal 3215 with Slip Ring|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1089858628||https://www.newegg.com/p/298-00HJ-001V2?Item=9SIAUXBH9W9177|
|07.04.2022|Not Suitable|HONGYI Micro PTZ Gimbal Motor 2204|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091077602; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091200895|not enough power|https://www.amazon.com/HONGYI-Gimbal-brushless-Bearing-Accessories/dp/B085L5BW9H/ref=pd_sbs_sccl_3/141-6533568-7761633?pd_rd_w=rW5J4&pf_rd_p=dfec2022-428d-4b18-a6d4-8f791333a139&pf_rd_r=KYJN9G1VVEMHN3Y9D9G4&pd_rd_r=2982e7f7-d4e0-4049-842a-92c8fea04631&pd_rd_wg=RNI8V&pd_rd_i=B085L5BW9H&psc=1|
|07.04.2022|Not investigated|Frameless Motors|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091338349; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091991271|need a bearing assembly, pobably too expensive|https://www.alliedmotion.com/brushless-motors/brushless-direct-drive-torque-motors/megaflux-frameless-direct-drive-torque-motors/|
|25.06.2022|still investigating|Wanzhida OT-EM3215BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094482805; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094516971; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1135422963; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1166189096https://github.com/scottbez1/smartknob/issues/16#issuecomment-1148311100https://github.com/scottbez1/smartknob/issues/16#issuecomment-1139714577|issue with static friction|http://www.wanzhida.cn/Products/otem3215bldc.html|
|04.05.2022|tested|JD Power DC-3515C|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094516971; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099168933; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1100721040; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1117413751|pricey, higher torque but also more cogging||
|14.04.2022|Not Suitable|GM4008H|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1098945225|cogging||
|14.04.2022|Not Suitable|20V-24V 2804 PTZ BLDC Motor NdFeB|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099193642; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099310471; |prob. Cogging, no diametric magnet|https://de.aliexpress.com/item/1005002533090215.html|
|21.04.2022|Not Suitable|PCB Stator|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1104518001; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1107442157 ; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1107450200|low torque|https://pcbstator.com/|
|03.05.2022|Not Suitable|3215 Motor see post|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1115875288|too expensive|From Johaan1314 see post|
|08.05.2022|Not investigated|Mini PTZ 12V 3215 272KV|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1120412865||https://www.aliexpress.com/item/4001356858801.html|
|10.05.2022|Not investigated|-|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1122448719||https://aliexpress.ru/item/1005002119459121.html|
|24.06.2022|Not Suitable|DC 20V-24V 2804 PTZ BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1127043579; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1165146553;https://github.com/scottbez1/smartknob/issues/16#issuecomment-1129060354; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1165750907|not smooth|https://de.aliexpress.com/item/1005003509784317.html|
|17.05.2022|Not Suitable|32mm diameter Motor with limiter|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1128759552|has limiter, can't be removed|https://de.aliexpress.com/item/1005003645403776.html|
|17.05.2022|probably not suitable|34,5mm BLDC with limiter|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1128883501|has limiter|https://de.aliexpress.com/item/1005002532537986.html|
|18.05.2022|Not investigated|260KV BLDC 2204|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1129557503; https://github.com/scottbez1/smartknob/issues/16#issuecomment-1130290445|not cheap|https://www.amazon.com/DAUERHAFT-Brushless-Efficiency-Drones-Gimbal/dp/B08S5JSD3Q; https://pl.aliexpress.com/item/4001128865882.html|
|28.05.2022|Not investigated|Yuneec 2715 180 KV BLDC NdFeB|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1140076757||https://pl.aliexpress.com/item/1005003644925099.html|
|28.05.2022|Not investigated|GB2204|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1140215632||https://www.aliexpress.com/item/32960476136.html|
|30.05.2022|Not investigated|GB2208 |https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906|||
|30.05.2022|Not investigated|GB36-1; TMC6300|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906|||
|30.05.2022|Not investigated|GL30|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906|||
|13.06.2022|Ordered|Mitsumi 12V BLDC|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1153447912||https://pl.aliexpress.com/item/4000386782519.html|
|23.06.2022|Not investigated|32mm BLDC 3205|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1164360697|||
|23.06.2022|Not investigated|iPower GM3506 with AS5048A Encoder|https://github.com/scottbez1/smartknob/issues/16#issuecomment-1164912017|pricey|https://www.robotshop.com/en/ipower-motor-gm3506-brushless-gimbal-motor-w-as5048a-encoder.html|
||

# Other options
## PCB Motor
*Such as designed by [Carl Bugeja](https://www.youtube.com/c/CarlBugeja)*
### Viability
- Can this type of motor provide enough torque within the power requirements? There is some debate, but [it's worth experimenting](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1132892857)

## 3D Printed motor: brushless
### Examples
- https://www.youtube.com/watch?v=Ha0ikqnP4vs
- https://www.youtube.com/watch?v=YsSm65DAcCg
### Viability
- Can this type of motor provide enough torque within the power requirements? _This is an open question_
- "motors require laminations and not just solid blocks of metal" ([Link to comment](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1132892857)) (Refers to the viability of using 3D-printed metal parts). _This is an open question_
### Design constraints
- The material used has to be able to handle some heat without deforming: "Windings get warm even when just in lower percentage duty cycle." ([C44Supra](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1089531471))
### Drawbacks
- No current designs that fit the smartknob. May have to be designed from scratch with multiple iterations requiring testing
- Limiting the printing to non-ferrous materials might limit the available torque
- Users would have to wind the coils themselves which is time-consuming and tedious
- Sourcing magnets might be difficult as there may be tight requirements for material, shape, and weight
## 3D Printed motor: other
*Add any potentially viable options here*

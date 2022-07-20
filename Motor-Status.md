# Status of the Motor
This page is dedicated to get an overview about the Motors and their respective suitability for this Project mentioned in the Issue https://github.com/scottbez1/smartknob/issues/16.

## Why is it hard to find a suitable motor?
The SmartKnob View requires a few motor properties that are tricky to find together:
- **Low/zero cogging (completely smooth rotation when off)** - This is the most important aspect and also hardest to find. The majority of cheap hobby BLDC motors (even one marketed as "gimbal" motors) have noticeable cogging, meaning the motors wants to snap to certain points when unpowered. Cogging torque must be extremely low for the SmartKnob so that the knob turns completely smoothly when no virtual detents are enabled, and to avoid the cogging torque "pulling" to an adjacent position when you let go of the knob. The original motor has essentially zero discernible cogging. Generally motors that use discrete neodymium 
- **High pole count and/or low "kv"** - In order to get smooth/precise angle control, it's useful to have more poles. This generally goes hand-in-hand with a low "kv" value, and both generally mean that the motor was specifically designed for low-speed operation and will be less likely to overheat when driven at low speeds with no airflow. The original motor has 7 pole-pairs and a KV around ~270.
- **Appropriate coil resistance** - Somewhere around The SmartKnob is designed around 5V USB operation using a USB-C connector, allowing theoretically up to 3A (but the TMC6300 motor driver currently used is limited to 2A). This means the motors need to be high enough resistance to avoid drawing too much current. The original motor has a U-V resistance of ~8 ohms, which results in a nice balance of torque vs heat. The design could be changed to accommodate a different voltage/current if absolutely necessary (e.g. using USB PD for higher voltage, and changing to a different motor driver), but this would result in substantial redesign.
- **Diametric encoder magnet** - In order to read the angle of the knob (and provide closed-loop haptic feedback), the SmartKnob uses a magnetic encoder, so the rotor needs to have some kind of diametric magnetic field that the encoder can read. Combined with the hollow shaft, this generally means the motor needs a diametric magnetic ring affixed to the rotor (though one could likely be sourced separately if needed)
- **Hollow shaft** - If you don't want an LCD screen, you don't need a hollow shaft, but otherwise the hollow opening diameter needs to be large enough for the physical support column for the LCD + its power/data wires. On the original design, this is an ID of ~6mm, which is barely enough for a 3d-printed support column and the 8 wires (+clearance). A smaller hollow shaft _could_ work, but would likely require **substantial** mechanical changes, such as using a thin-walled brass tube.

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

# Current status
(updated 2022-06-26)

There are 2 promising options:
- Wanzhida OT-EM3215BLDC - this appears to be the original motor manufacturer, and I have received samples and sent an original motor to them to confirm production parameters. This is the most promising option.
- JD-Power MY-3515C - this is a really well-built motor (higher build quality than the Wanzhida motor). This has the 2nd least cogging torque of all motor options I've tested (2nd only to the original/OT-EM3215BLDC), so it's still a possible option. Mechanically, the knob would need to be made ~5-10mm taller to fit this motor, and the PCB would need a redesign of mounting holes for it.

I am also currently in talks with a US electronics manufacturer/retailer about possibly distributing motors once selected. More info to come!

# Overview
>lastest post checked 20.07.2022 https://github.com/scottbez1/smartknob/issues/16#issuecomment-1189671077

|Last updated | Photo |	Status | Motor Name | Mentions | Note | Motor |
|---|---|---|---|---|---|---|
||![image](https://user-images.githubusercontent.com/414890/175827965-989b21fd-2375-4a99-a8be-1f164bb4af3b.png)|Out of Stock|Micro Mini 32mm Hollow Shaft Brushless Ptz Motor Aperture 6mm||Original motor|[Link](https://www.aliexpress.com/item/3256801198035239.html)|
|14.03.2022|![image](https://user-images.githubusercontent.com/414890/175828011-b9d22cd6-fdd0-4613-acf6-b9887033a7b2.png)|Out of Stock|12V 3215 272KV|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1067111445)||[Link](https://www.aliexpress.com/item/4001356858801.html)|
|06.04.2022||Not investigated|Cubemars|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079658082); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1089705281)|little cogging|[Link](https://store.cubemars.com/)|
|27.03.2022|![image](https://user-images.githubusercontent.com/414890/175828043-fa3fdce2-2f65-4d44-afef-cbbf39c0a4fa.png)|Out of Stock/Not Suitable|Micro 3413 Modell|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079810381)|Looks similar to original, but different size and hole pattern|[Link](https://www.aliexpress.com/item/1005003751799249.html)|
|27.03.2022|![image](https://user-images.githubusercontent.com/414890/175828093-970a6739-a2c8-4330-98cb-5ccde295a106.png)|Not Suitable|standard t-motor GB2208|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098)|probably too thick|standard t-motor GB2208|
|20.07.2022|![image](https://user-images.githubusercontent.com/414890/175828120-99594e09-a4cb-4504-a16f-12d758b6ef08.png)|Not Suitable|MiTooT/Flycat/whatEverRandomName 2805 motors|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1189671077)|noticable Cogging|[Link](https://www.aliexpress.com/item/32953126469.html)|
|27.03.2022|![image](https://user-images.githubusercontent.com/414890/175828199-6c2fb967-c36a-4f55-a218-4a4dc7687051.png)|Not investigated|2204 260KV / 2804 100KV / 2805 140KV Gimbal motor|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079940098)||"Lidar" motor" [Link](https://www.aliexpress.com/item/1005004036821327.html)|
|28.03.2022||Not Suitable|2804 140KV Brushless Gimbal Motor|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1080893204)|too much cogging torque, poor internal construction||
|14.04.2022|![image](https://user-images.githubusercontent.com/414890/175828220-962ea589-aa1f-45d9-bc4c-b1fd896dda26.png)|Not Suitable|DC 20V-24V NdFeB PTZ Motor|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1079811633); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1080893204); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099193642); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099310471); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099615174)|too much cogging torque|[Link](https://www.aliexpress.com/item/1005001968864724.html)|
|12.05.2022|![image](https://user-images.githubusercontent.com/414890/175828251-09782783-c1ab-40d1-b69b-6b3cc8589213.png)|Not Suitable|Flashhobby BGM2606-90T|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082392191); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1124537861)|too much cogging|[Link](https://www.alibaba.com/product-detail/Flashhobby-GBM2606-90T-brushless-DC-motor_1600077006273.html)|
|30.03.2022||Not investigated|GBM2804H-100T|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082488956)||GBM2804H-100T|
|30.03.2022||Not investigated|-|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1082573279)||[Link](https://www.aliexpress.com/item/10000203187344.html)|
|30.03.2022||wait for sample pricing|GBM2606|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083560338)|smaller ID||
|30.03.2022||wait for sample pricing|GBM2608 |[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083560338)|taller||
|01.04.2022||might be unsuitable|Using HDD BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1083959309); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085245092); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1123235674)|need to modify shaft, usually low torque||
|31.03.2022||Not relevant|-|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085057893); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750)|not relevant Link, likely the same seller of original Motor or a Reseller|[Link](https://www.lazada.sg/products/micro-mini-32mm-hollow-shaft-brushless-ptz-motor-aperture-6mm-for-small-uav-brushless-gimbal-motor-handheld-camera-gimbal-i2117859748-s11989139490.html?spm=a2o42.searchlist.list.33.68087f8fAZyb85&search=1)|
|05.04.2022||Sample order placed|jdpowersky DC-3514C|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085137525); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086583700)|Vendor replied already|[Link](http://www.jdpowersky.com/en/p-info.aspx?cid=1&id=46) OR Alibaba [Link](https://www.alibaba.com/product-detail/JD-power-DC-3514C-2804-hollow_60489120691.html?spm=a2700.shop_plgr.41413.37.95ae517fSFGbWm) OR [Link](https://jdpowersky.en.alibaba.com/productgrouplist-803362553/Flat_outrunner_gimbal_Series.html?spm=a2700.shop_plgr.98.3)|
|05.04.2022||Sample order placed|jdpowersky DC-3518C|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085137525); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086583700)|Vendor replied already|[Link](http://www.jdpowersky.com/en/p-info.aspx?cid=1&id=49) OR [Link](https://jdpowersky.en.alibaba.com/productgrouplist-803362553/Flat_outrunner_gimbal_Series.html?spm=a2700.shop_plgr.98.3)|
|01.04.2022||Investigating|PM3505 with encoder|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085208154); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1085263750)|Currently investigating|[Link](https://de.aliexpress.com/item/33027092449.html?gatewayAdapt=glo2deu)|
|01.04.2022||Investigating|GBM2804R 2804 Gimbal Motor|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086243455)||Power Motor GBM2804R 2804 Gimbal Motor with Aluminum case /Slipring /AS5048A Magnetic Encoder for camera stabilizer|
|02.04.2022||Not investigated|-|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086710111)|customizable in Bulk|[Link](https://www.starselectron.com/se-bldc-e2804-ptz-motor-camera-motor/)|
|20.04.2022||Not Suitable|thin gap frameless BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086920667); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1101823915); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1104478946)|price per unit 1455 $, handmade|[Link](https://www.thingap.com/standard-products-slotless-frameless-brushless-bldc-high-torque-to-weight-ratio-large-through-hole-motor/)|
|04.04.2022||may not be in Stock for long|32mm diameter BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086921100); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086934925); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1087022882); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091023188)|can't be opened without damage, may deplete fast|[Link](https://www.aliexpress.com/item/1005003645403776.html)|
|03.04.2022||Ordered, waiting for arrival|-|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1086933211)||[Link](https://gbr.grandado.com/products/micro-mini-32mm-hollow-shaft-brushless-ptz-motor-aperture-6mm-for-small-uav-brushless-gimbal-motor-handheld-camera-gimbal?gclid=CjwKCAjwi6WSBhA-EiwA6Niok49qBVjhUWv4ciKbsTjD6yXHCEdTRbQOHq_k5nJFHh707kAINS8joxoCepIQAvD_BwE&variant=UHJvZHVjdFZhcmlhbnQ6NjM0MjIxNzg)|
|04.04.2022||Not investigated|CD drive Motor|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1087856199)||[Link](https://www.aliexpress.com/item/1005002796883765.html)|
|05.04.2022||Make to order|32mm diameter with hollow Shaft|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1088455179)||[Link](https://www.aliexpress.com/item/1005001384349991.html)|
|06.04.2022||Requested seller|12V Hollow Shaft Brushless Gimbal 3215 with Slip Ring|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1089858628)||[Link](https://www.newegg.com/p/298-00HJ-001V2?Item=9SIAUXBH9W9177)|
|07.04.2022||Not Suitable|HONGYI Micro PTZ Gimbal Motor 2204|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091077602); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091200895)|not enough power|[Link](https://www.amazon.com/HONGYI-Gimbal-brushless-Bearing-Accessories/dp/B085L5BW9H/ref=pd_sbs_sccl_3/141-6533568-7761633?pd_rd_w=rW5J4&pf_rd_p=dfec2022-428d-4b18-a6d4-8f791333a139&pf_rd_r=KYJN9G1VVEMHN3Y9D9G4&pd_rd_r=2982e7f7-d4e0-4049-842a-92c8fea04631&pd_rd_wg=RNI8V&pd_rd_i=B085L5BW9H&psc=1)|
|07.04.2022||Not investigated|Frameless Motors|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091338349); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1091991271)|need a bearing assembly, pobably too expensive|[Link](https://www.alliedmotion.com/brushless-motors/brushless-direct-drive-torque-motors/megaflux-frameless-direct-drive-torque-motors/)|
|13.07.2022||still investigating|Wanzhida OT-EM3215BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094482805); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094516971); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1135422963); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1166189096); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1148311100) ;[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1139714577); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1182721701)|issue with static friction|[Link](http://www.wanzhida.cn/Products/otem3215bldc.html)|
|04.05.2022||tested|JD Power DC-3515C|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1094516971); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099168933); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1100721040); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1117413751)|pricey, higher torque but also more cogging||
|14.04.2022||Not Suitable|GM4008H|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1098945225)|cogging||
|14.04.2022||Not Suitable|20V-24V 2804 PTZ BLDC Motor NdFeB|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099193642); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1099310471); |prob. Cogging, no diametric magnet|[Link](https://de.aliexpress.com/item/1005002533090215.html)|
|21.04.2022||Not Suitable|PCB Stator|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1104518001); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1107442157) ; [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1107450200)|low torque|[Link](https://pcbstator.com/)|
|03.05.2022||Not Suitable|3215 Motor see post|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1115875288)|too expensive|From Johaan1314 see post|
|08.05.2022||Not investigated|Mini PTZ 12V 3215 272KV|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1120412865)||[Link](https://www.aliexpress.com/item/4001356858801.html)|
|10.05.2022||Not investigated|-|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1122448719)||[Link](https://aliexpress.ru/item/1005002119459121.html)|
|24.06.2022||Not Suitable|DC 20V-24V 2804 PTZ BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1127043579); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1165146553);[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1129060354); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1165750907)|not smooth|[Link](https://de.aliexpress.com/item/1005003509784317.html)|
|17.05.2022||Not Suitable|32mm diameter Motor with limiter|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1128759552)||has limiter, can't be removed|[Link](https://de.aliexpress.com/item/1005003645403776.html)|
|17.05.2022||probably not suitable|34,5mm BLDC with limiter|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1128883501)||has limiter|[Link](https://de.aliexpress.com/item/1005002532537986.html)|
|18.05.2022||Not investigated|260KV BLDC 2204|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1129557503); [Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1130290445)|not cheap|[Link](https://www.amazon.com/DAUERHAFT-Brushless-Efficiency-Drones-Gimbal/dp/B08S5JSD3Q); [Link](https://pl.aliexpress.com/item/4001128865882.html)|
|28.05.2022||Not investigated|Yuneec 2715 180 KV BLDC NdFeB|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1140076757)||[Link](https://pl.aliexpress.com/item/1005003644925099.html)|
|28.05.2022||Not investigated|GB2204|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1140215632)||[Link](https://www.aliexpress.com/item/32960476136.html)|
|30.05.2022||Not investigated|GB2208 |[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906)|||
|30.05.2022||Not investigated|GB36-1; TMC6300|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906)|||
|30.05.2022||Not investigated|GL30|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1141385906)|||
|13.06.2022||Ordered|Mitsumi 12V BLDC|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1153447912)||[Link](https://pl.aliexpress.com/item/4000386782519.html)|
|23.06.2022||Not investigated|32mm BLDC 3205|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1164360697)|||
|23.06.2022|![image](https://shop.iflight-rc.com/image/cache/catalog/product/%20iPower-Motor-GM3506-Gimbal-Motor/%20GM3506-Gimbal-Motor%20(5)-1000x1000.jpg)|Not investigated|iPower GM3506 with AS5048A Encoder|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1164912017)|can be found without the encoder for cheaper|[Link](https://www.robotshop.com/en/ipower-motor-gm3506-brushless-gimbal-motor-w-as5048a-encoder.html); [Link](https://www.aliexpress.com/item/2255800539949115.html?gatewayAdapt=4itemAdapt)|
|02.07.2022||Not investigated|Micro PTZ Motor DC12V 3205|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1172766339)||[Link](https://www.aliexpress.com/item/3256804199125287.html)|
|06.07.2022||Not investigated| Gimbal Motor 2204 260KV|[Link](https://github.com/scottbez1/smartknob/issues/16#issuecomment-1175940397)||[Link](https://de.aliexpress.com/item/32960476136.html)|
|||||||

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

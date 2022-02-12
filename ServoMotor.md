# Servo Motor

This document introduces servo motors.

# Overview
| No. | Manufacturer | Image | Name | Torque [kgf $\cdot$ cm] | Speed [s/60$\degree$] | Price [JPY] |
| --- | ------------ | ---- | ------ | ----- | ----- | ----- |
| 1 | ROBOTIS | <img src='./fig/xl430-w250.png' width=100> | [XL430-W250](https://e-shop.robotis.co.jp/product.php?id=40) | 14.7 | 0.164 | 5,500 |
| 2 | ROBOTIS | <img src='./fig/xm430-w350.jpg' width=100> | [XM430-W350](https://e-shop.robotis.co.jp/product.php?id=44) | 40.18 | 0.217 | 24,948 |
| 3 | KONDO | <img src='./fig/krs-2552r2hv.jpg' width=100> | [KRS-2552R2HV ICS](https://kondo-robot.com/product/03197) | 14.0 | 0.14 | 7,700 |
| 4 | KONDO | <img src='./fig/krs-2572r2hv.jpg' width=100> | [KRS-2572R2HV ICS](https://kondo-robot.com/product/03200) | 25.0 | 0.13 | 12,100 |
| 5 | KONDO | <img src='./fig/krs-4034hv.jpg' width=100> | [KRS-4034HV ICS](https://kondo-robot.com/product/krs-4034hv-ics) | 41.7 | 0.17 | 17,600 |
| 6 | KONDO | <img src='./fig/krs-5054hv.jpg' width=100> | [KRS-5054HV ICS H.C](https://kondo-robot.com/product/03180) | 58.6 | 0.17 | 22,000 |
| 7 | Futaba | <img src='./fig/rs601cr.jpg' width=100> | [RS601CR](https://kondo-robot.com/product/03180) | 21.0 | 0.17 | 20,900 |
| 8 | Futaba | <img src='./fig/rs406cb.jpg' width=100> | [RS406CB](http://www.futaba.co.jp/robot/command_type_servos/rs406cb) | 28.0 | 0.11 | 20,460 |
| 9 | Futaba | <img src='./fig/rs405cb.jpg' width=100> | [RS405CB](http://www.futaba.co.jp/robot/command_type_servos/rs405cb) | 48.0 | 0.22 | 20,460 |
| 10 | Vstone | <img src='./fig/vs-s055.jpg' width=100> | [VS-S055](https://www.vstone.co.jp/products/vs_s055/index.html) | 5.5 | 0.16 | 4,400 |



# DYNAMIXEL (ROBOTIS)
## Control Unit

| Image | Name | Price (JPY) |
| ----- | ---- | ----- |
| <img src='./fig/u2d2.jpg' width=100> | [U2D2](https://e-shop.robotis.co.jp/product.php?id=190) | 5,500 |
| <img src='./fig/u2d2_phb.png' width=100> | [U2D2 PHB Set](https://e-shop.robotis.co.jp/product.php?id=325) | 3,300 |
| <img src='./fig/dynamixel_ac_adapter.png' width=100> | [AC Adapter](https://e-shop.robotis.co.jp/product.php?id=331) | 5,918 |

You need [U2D2](https://e-shop.robotis.co.jp/product.php?id=190) to control DYNAMIXEL Series servos.
It has micro USB connector and you can communicate with each servo via U2D2.

## DYNAMIXEL SDK
> [DYNAMIXEL SDK](https://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_sdk/overview/) is a software development kit that provides DYNAMIXEL control functions using packet communication.

### Supported Language
> - **C**: *Dynamic library and source code of this library and examples
> - **C#, Java, MATLAB, LabVIEW**: Support based on dynamic library using C language
> - **C++**: *Dynamic library and source code of this library and examples
> - **Python**: Python module and examples
> - **ROS**: ROS library using C++ and Python modules


# KRS Series (KONDO)
## Control Unit
<img src='./fig/kondo_dual_usb_adapter.jpg' width=100>

Price: 6,600 (JPY)

[Tutorial](https://kondo-robot.com/faq/serial-servo-method-tech)


## References
- [KRSサーボモータ(近藤科学)をRaspberry Piで動かす](https://www.oki-lab.net/entry/post-584)
- [RaspberryPiとPythonを使ってICS規格のシリアルサーボを動かす](https://qiita.com/_L0e/items/527c8d80c62eadff652f)


# RS Series (Futaba)
## Control Unit
<img src='./fig/futaba_control_unit.jpg' width=100>

Price: 16,500 (JPY)


## References
- [PCからサーボを動かそう　Futaba編](https://www.rt-shop.jp/blog/archives/9126)

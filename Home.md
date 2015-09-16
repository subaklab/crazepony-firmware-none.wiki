# 참고자료
 * [STM32F103 Datasheet](http://www.st.com/web/en/resource/technical/document/datasheet/CD00161566.pdf)
 * STM32F103T8U6 

# Code 분석

## Control : NRF에서 Data 받는 처리

## Driver : Drone과 연결된 장치들을 위한
* LED
  * 상태 우선순위에 따라서 점멸
* Battery (아날로그 포트 이용해서 배터리 체크)
  * HMC5883L
    * 3축 Digital Compass
    * MPU6050이랑 붙여서 사용하는 방법도 있다는데. 한방에 해결..?
  * MPU6050 6축 ((Gyro + Accelerometer) MEMS MotionTracking™ Devices)
      * ![MPU6050](http://43zrtwysvxb2gf29r5o0athu.wpengine.netdna-cdn.com/wp-content/uploads/2014/12/mpu-6000-family-diagram.png)
      * [MPU-6050](http://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/)
* Motor (Pulse Width Modulation)
      * [MPU-6050 Datasheet](http://store.invensense.com/ProductDetail/MPU6050-InvenSense-Inc/422200&pid=1135)
  * pulse로 모터 조정(ESC와 비슷한 역할)
  * ms5611 
    * Barometric, 기압
  * NRF24L01
    * 2.4GHz RF
  * IIC (stm32 I2C protocol)
  * DMP (Digital Motion Processor, MPU6050)
  * BT (UART이용. Bluetooth)

## Lib : Chip 구동을 위한 Lib(칩 제조사 제공)
  * misc.c
  * gpio
  * rcc (real-time clock control),  Reset and Clock Control
  * tim (timer)
  * usart (Universal Synchronous Asynchronous Receiver Transmitter)
  * i2c
  * spi
  * pwr (power control)

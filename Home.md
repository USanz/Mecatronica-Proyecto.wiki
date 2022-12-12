
<div align="center">

![RoBall logo](https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/RoBall_logo.gif)

</div>

# Project summary ☑️  

<img src="https://user-images.githubusercontent.com/69701088/206723670-de9b3584-2c27-4316-8116-7304dcddfce0.gif" width="400" height="250"/>
<!---img src="https://user-images.githubusercontent.com/69701088/206730027-30f36f1f-48d3-4e30-a970-4cde0afa2c11.gif" width="300" height="300"/-->
<img src="https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/ball_inside.gif" width="400" height="250" />

RoBall is project was made for the fourth-year "Mechatronics" subject of Software Robotics Engineering.
The goal was to create an all-terrain spherical displacement robot at an affordable cost.

This it the first open source robot with these characteristics, since we have seen other robots that works with interior wheels but not moving its own weight as our robot does.

<!---
## ---
Seguiremos varias fases para la creación del proyecto, las cuales serán desarrolladas cada una en una página distinta de la wiki:

 - [Fase de ideas](https://github.com/USanz/Mecatronica-Proyecto/wiki/Fase-de-ideas)
 - Fase de pruebas y adquisición de materiales.
 - Fase de maquetado y diseño.
 - Fase de retoques.
 - Fase final.
-->

# Materials :hammer_and_wrench: 


| Material | Description | Link | Price |
| --- | --- | --- | --- |
| Batery | BAKTH 7.2V 4000mAh NiMH RC | [:battery: ](https://www.amazon.es/gp/product/B07R3BML88/ref=ppx_yo_dt_b_asin_title_o04_s01ie=UTF8&psc=1) | 25€|
| Battery charger | Smart NIMH/NICD Battery Charger | [:electric_plug:](https://www.amazon.es/gp/product/B089VXJ1NJ/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)  | 17€|
| 9V Battery | Rechargeable 9V 600mAh battery | [:battery:](https://es.aliexpress.com/item/1005003612921130.html?pdp_npi=2%40dis%21EUR%21%E2%82%AC%2010%2C69%214%2C28%20%E2%82%AC%21%21%21%21%21%40211b4cff16706035266335711ea7c2%2112000026493716445%21btf&_t=pvid%3Aafb78153-51a7-40c6-878d-22018607d2af&afTraceInfo=1005003612921130__pc__pcBridgePPC__xxxxxx__1670603526&spm=a2g0o.ppclist.product.mainProduct&gatewayAdapt=glo2esp)  | 5€|
| Volatile regulator  | DC a DC Buck Converter LM2596 | [:potable_water:](https://www.amazon.es/gp/product/B08LVZL61S/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)  | 3€|
| Servo  | Servo High Torque 20KG  | [:gear:](https://www.amazon.es/gp/product/B07QFJ7L4C/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)|20€|
| Motors Kit | DC 6V 280 RPM 25GA370 Encoder Motor Set 4mm| [:car:](https://www.amazon.es/gp/product/B07NKT3DSM/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)|20€|
| Ball  | 25cm Ferret Ball | [:football:](https://www.amazon.es/gp/product/B003VIZ008/ref=ppx_yo_dt_b_asin_title_o07_s00?ie=UTF8&psc=1)  | 15€|
| Arduino  | Arduino UNO | [:computer:](https://es.aliexpress.com/item/32831857729.html?spm=a2g0o.productlist.0.0.325d62deMRLboD&algo_pvid=e3ebf41f-9020-41ba-b85b-47aa71cf3e8c&algo_exp_id=e3ebf41f-9020-41ba-b85b-47aa71cf3e8c-0&pdp_ext_f=%7B%22sku_id%22%3A%2210000006252273245%22%7D&pdp_npi=2%40dis%21EUR%214.52%213.57%21%21%21%21%21%402100bddb16705930599964320e8c39%2110000006252273245%21sea&curPageLogUid=xGG6BsFkdpU1) | 3€|
| Shield  | Motor Control L293D  | [:shield:](https://es.aliexpress.com/item/32321070949.html?pdp_npi=2%40dis%21EUR%21%E2%82%AC%201%2C67%211%2C67%20%E2%82%AC%21%21%21%21%21%40211b5e2116705929724078389eed6f%2150856396413%21btf&_t=pvid%3Ab7b1c825-d2f8-4246-a92f-5e8af731aa65&afTraceInfo=32321070949__pc__pcBridgePPC__xxxxxx__1670592972&spm=a2g0o.ppclist.product.mainProduct&gatewayAdapt=glo2esp) |  3€|
| Bluetooth module | Arduino Bluetooth module HC-05 | [:phone:](https://www.amazon.es/TECNOIOT-Integrated-Bluetooth-Module-Wireless/dp/B07J66PR6B/ref=sr_1_5?keywords=arduino+bluetooth+shield&qid=1670593003&sr=8-5) | 10€|
| Wood | 2.1cm birch phenolic plywood board | [:deciduous_tree:](https://www.leroymerlin.es/productos/madera/tablas-y-tableros/tableros-de-contrachapado/tablero-contrachapado-fenolico-abedul-de-125x250x2-1-cm-anchoxaltoxgrosor-81867830.html) | --|
| Total |  |  | 121€ |

These materials and prices are orientative, feel free to carry out the project in best way ;)

# Mechanics :gear:  

This robot consist on a pendulum inside of a sphere.
One end of the pendulum is attached to the servo, whose rotation axis matches the center of the sphere in order to move it, while the other tip has most of the weight (batteries and iron pieces), to make this point always the lowest of the robot.
This is possible because this pendulum is always hanging from the rotation axis of the sphere, which is perpendicular to the rotational axis of the pendulum.

There are DC motors at both ends of the sphere axis. They are connected in reverse as they are pointing in different senses of the same direction, to ensure that the positive and negative velocities will move the robot forward and backward respectively.
When the robot is inside the sphere (the ferret ball), the motors will move it forward or backward when the servo will tilt it to the left or to the right as the weight in it, is changing the mass center to tilt the sphere axis and turn when moving.
It is important to say that the robot will only tilt but not move if the motors are at velocity 0, the same way as if you turn the steering wheel of a car without accelerating.

<div align="center">

<img src="https://user-images.githubusercontent.com/69701088/206790990-3f7ed352-b13c-472f-8016-a308913982b9.jpeg" width="250" height="350" />
<img src="https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/assembly.png" width="200" height="350" /> 
<img src="https://user-images.githubusercontent.com/69701088/206741958-7ad5d247-9b4e-49bf-9e83-15ed5214b37d.png" width="250" height="350" />

</div>

## 3D Printed Parts <img src="https://media.giphy.com/media/l2JhwdnrGvfnoXrzi/giphy.gif" width="45" height="45"/>

### - Ball Fasteners

They are fitted to the caps of the ball by one side and to the motor by the other.

<img src="https://user-images.githubusercontent.com/69701088/206740027-ca699ed6-e523-493d-93c4-8f133a6fcc51.gif" width="650" height="287" />
<img src="https://user-images.githubusercontent.com/69701088/206794889-d5b22dd2-60d5-45d6-b647-a158a496c37b.gif" width="235" height="287" />

<img src="https://user-images.githubusercontent.com/69701088/206932700-d49ebe64-1008-4b8a-930a-8a6e95d03774.gif" width="300" height="300" />

### - Counterweight

It is and arm to keep the weight as lower as possible while supporting it. At the same time it is attached to the servo.
We want the the weight to be as lower as we can because the inertia grows with the mass and with the squared distance, so we search for an equilibrium between putting to much weight to make the lower part of the robot to be always down and to put it as far as we can to have the most inertia when turning. This way we can put less weight but further away from the center, which will help the servo to move it.

<img src="https://user-images.githubusercontent.com/69701088/206932729-0b9982c6-f038-4c06-9c21-d8f346a5a89a.gif" width="300" height="300" />
<img src="https://user-images.githubusercontent.com/69701088/206868747-aa6e59a8-9bdb-44c3-a43b-d4fa6b42d427.png" width="300" height="300" />

### - Servo clamp

It acts as a stop not to drop the servo as it is fitted into a hole.

We also designed it with holes for the screws.

<img src="https://user-images.githubusercontent.com/69701088/206933018-12debd07-eed4-433b-ab87-6b8a7465158c.gif" width="300" height="300" />
<img src="https://user-images.githubusercontent.com/69701088/206868728-42e6bb73-d078-49e6-b45c-9c7df2e409d5.png" width="300" height="300" />


## Wood Parts <img src="https://media.giphy.com/media/qRe6xgfn9QNLa/giphy.gif" width="45" height="45"/>

This part can also be 3D printed but we made it with wood to save time as it was a relatively big piece.

<img src="https://user-images.githubusercontent.com/69701088/206790123-b5071a82-e1f8-4e05-a615-35d3c160413b.jpeg" width="250" height="350" />
<img src="https://user-images.githubusercontent.com/69701088/206790601-1783f475-31b6-49c6-a240-02bc797405cb.jpeg" width="250" height="350" />

# Electric :zap: 

As it can be seen in the image we feed the Arduino with the 9V battery and the motors with the big 7.2V battery that is connected to the shield (DON'T FORGET TO REMOVE THE EXTERNAL POWER JUMPER). We also feed the servo with this 7.2V battery but we lower the voltage to ~5V since it doesn't accept that much voltage.

Motors and servo are connected to the motor controller shield, and as explained before, one motor is connected opposite of the other.
Tough the data pin of the servo is connected to the servo pins of this shield it is internally attached to the pin 9, because this shield maps the 9 and 10 pins of the Arduino to its servo pins.

The Bluetooth module is connected to A0 and A1 pins, that are used to communicate via serial as the original Arduino RX (0) and TX (1) pins. We changed these pins via software. The reason of this change is because original RX and TX pins are covered by the shield and we would have to disconnect and reconnect again the module every time we uploaded code to the Arduino since this RX and TX pins are used internally when uploading.

<img src="https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/wiring_diagram.png" width="350" height="350" />
<img src="https://user-images.githubusercontent.com/69701088/206792067-4bb2fd27-7b3b-494e-a6f6-dbaa014e6a80.gif" width="250" height="350" />
<img src="https://user-images.githubusercontent.com/69701088/206730027-30f36f1f-48d3-4e30-a970-4cde0afa2c11.gif" width="300" height="350"/>

# Control / Programming :man_technologist: 

We first used the normal joystick but we realized that this way we couldn't have the maximum velocity and angle at the same time, so we came up with this idea:

## Squared Joystick 🕹️ 

With a virtual squared joystick we could place our point on a corner of this square to maximize both velocity and angle.

To do this we first limit the maximum and minimum bounds of both axes just like in this image.

<img src="https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/squared_joystick.png" width="350" height="350" />
<!---img src="https://user-images.githubusercontent.com/69701088/206793829-51a5fee8-352a-4bcf-a8a6-0e145515064f.gif" width="500" height="350" /-->
<img src="https://github.com/USanz/Mecatronica-Proyecto/blob/main/doc/ball_inside.gif" width="500" height="350" />

Then, we convert from polar coordinates to cartesian coordinates to get the x and y from the angle and distance (strength) of the joystick.

Having done that we map the x coordinate to the servo range, [50, 80], and they coordinate to the motors range, [-255, 255].

Testing the movement of the robot we concluded that adding more weight to the pendulum worked better when turning and stabilizing itself, in this case we added exactly 72 iron pieces of 5g, which adds up to 360g.

# Functionality Test 🚀 

<img src="https://user-images.githubusercontent.com/69701088/206865163-e1464a41-9163-490a-b756-b9dd49a44b07.gif" width="640" height="288" />
<img src="https://user-images.githubusercontent.com/69701088/206865887-115545f8-db78-4315-b240-583b8bbdd706.gif" width="640" height="352" />
<img src="https://user-images.githubusercontent.com/69701088/206866402-a433b535-39ee-43a7-8411-d5e9d24c1bc8.gif" width="640" height="288" />
<img src="https://user-images.githubusercontent.com/69701088/207114369-04e47a8c-7acb-4c16-b17e-7f83a65ad04f.gif" width="640" height="288" />

[![Alt text](https://user-images.githubusercontent.com/69701088/207117877-d883d8e8-9320-4a8d-b9c0-691d6a467f4a.png)](https://youtu.be/OJJX1gVyPMo)

# Authors:

 - [Unai Sanz](https://github.com/USanz)
 - [Javier De La Canóniga](https://github.com/javi-dbgr)
 - [Jorge Rando](https://github.com/jorgerando) <img src="https://cultofthepartyparrot.com/parrots/hd/githubparrot.gif" width="20" height="20"/>
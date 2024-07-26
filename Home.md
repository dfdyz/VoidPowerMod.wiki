# 虚空动力 ComputerCraft 外设API手册 & 食用指南

## EngineController（引擎中控器）

作用：通过ComputerCraft中的电脑来驱动飞船。

当方块被加载的时候，会自动设置为待机模式。

待机模式下，会提供高额的旋转阻尼和运动阻尼以保持船体静止。通过连接CC可开关待机模式。



当控制器所在的船上驱动质量总和小于船体质量时（引擎太少、转速不够或应力过载），控制器将无法驱动飞船（会瞬间阳痿，请保证引擎有持续且稳定的应力供应）。



### CC外设API

方法(参数): 返回值类型




#### getId(): long

返回：船的数字ID



#### getName(): string

返回：船的名字



#### getMass(): double

返回：船的质量



#### getMomentOfInertiaTensor(): table  ->  Matrix3x3

返回：船体当前的惯性张量（3x3矩阵）。



#### getOmega(): table -> vector3

返回：船当前的角速度



#### getRotation(): table -> quaternion

返回：船当前的旋转姿态



#### *getPosition(): table -> quaternion*

*返回：船当前的世界坐标*



#### *getVelocity(): table -> quaternion*

*返回：船当前的速度*



#### getFaceVector(): table -> vector3

返回：控制器箭头朝向（世界坐标系）



#### getFaceRaw(): table -> vector3

返回：控制器方块朝向（船坐标系）



#### getRoll(): double

#### getYaw(): double

#### getPitch(): double

返回：滚转，偏航，俯仰



#### isOnShip(): boolean

返回：控制器是否在船上



#### getRotationMatrix(): table -> Matrix4x4

返回：船体当前姿态的旋转矩阵。



#### getMassCanDrive(): double

返回：当前该船上的引擎可驱动的总质量



#### applyInvariantForce(double x, double y, double z): void

作用：施加一个恒力（时长为1物理帧）



#### applyInvariantTorque(double x, double y, double z): void

作用：施加一个恒定扭矩（时长为1物理帧）



#### applyInvariantForceToPos(double px, double py, double pz, double fx, double fy, double fz): void

作用：在指定坐标处施加一个恒力（时长为1物理帧）



#### applyRotDependentForce(double x, double y, double z): void

作用：以船自身为参照系，对船施加一个恒力（时长为1物理帧）



#### applyRotDependentTorque(double x, double y, double z): void

作用：以船自身为参照系，对船施加一个恒定扭矩（时长为1物理帧）



#### applyRotDependentForceToPos(double px, double py, double pz, double fx, double fy, double fz): void

作用：以船自身为参照系，对船指定坐标处施加一个恒力（时长为1物理帧）



### CC系统事件（os.pullEvent）

#### phys_tick: table -> physShipData

触发时机：每物理帧触发一次

事件返回值：船当前帧的运动信息（线速度，角速度，姿态等）



### API相关数据类型

#### vector3: table

成员：x,y,z



#### quaternion: table

成员：x,y,z,w



#### Matrix3x3: table\[3\]\[3\]

二维数组



#### Matrix4x4: table\[4\]\[4\]

二维数组



#### physShipData: object: table

成员：

​	getInertia(): table -> inertiaInfo

​		返回：惯性信息（惯性张量矩阵和质量）。

​	getPoseVel(): table -> poseInfo

​		返回：姿态信息。

​	getYaw(): double

​	getPitch(): double

​	getRoll(): double

​		返回：偏航，俯仰，滚转

​	getBuoyantFactor(): double

​		返回：浮力系数

​	transformOmega(double x, double y, double z): table -> vector3

​		返回：使用惯性张量变换扭矩（tensor x torque）。



#### inertiaInfo: table

成员字段：

​	momentOfInertiaTensor: Matrix3x3

​		当前惯性张量矩阵

​	mass: double

​		当前质量



#### poseInfo

成员字段：

​	velocity: vector3                   速度

​	omega: vector3                    角速度

​	pos: vector3                          坐标

​	rot: quaternion                     旋转

​	yaw,pitch,row: double         偏航，俯仰，滚转

​	up: vector3                             船坐标系的y轴在世界坐标系中的指向



### Tips

请使用phys_tick来获取船的运动信息，并随事件同步执行 applyForce 等操作。



## VoidEngine （虚空引擎）

根据转速消耗应力，提供驱动质量上限（可叠加，类似尤里卡的炉子）

驱动质量计算公式： 转速 x EngineStressPerRPM x EngineMassPerStress

EngineStressPerRPM 和 EngineMassPerStress 可在配置文件中更改，默认分别为 8 和 10000



### GlassScreen（玻璃屏幕，不要在意物品id为什么是hologram，本来想做投影的，但是cc的屏幕代码里面一堆闭包和非原版管线，太麻烦了）

和原版的monitor一样。但是多了setTransparentMode(boolean)和setTransparentColor(colour)

colour是cc的api里面那个
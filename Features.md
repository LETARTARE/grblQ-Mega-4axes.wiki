To select the desired axis, you must use the file 'grbl/default.h'.

Assume that you want a **rotary** axis named **A** (rotates around the axis 'X')

At line 40 you will find :

`/// ====> You must choose only one type, but not both  <====`

`//#define AXIS_Q_TYPE 	LINEAR  	//  false -> linear`

`#define AXIS_Q_TYPE 	ROTARY 		//  true  -> rotary`

then at line 57 you : 

`// rotary axis`

 `#define AXIS_Q 	AXIS_A /// ==> You must choose your rotary fourth axis  <==`

From the line 76 you set define the common characteristics of
 - stepper motors
 - power interface
 - pitch screw for linear axis
 - ratio_table for rotary axis


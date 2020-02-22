# Magnetic Encoder
* Managed to read from encoder using arduino. We read [the datasheet](https://www.mouser.com/datasheet/2/588/AS5601_DS000395_3-00-1512703.pdf) and found that the registers for raw angle for 0x0E and 0x0F. Upon reading the registers using getAngle() we get values of all 1s.
* We were not sure if there is a register we need to read to before reading data from it. We tried pairing the 3v and 5v input as read on datasheet.
* Need help reading from board.

# Drive Discussion
## Agreeing on a Common Angle
We are thinking of using all angles of wheels relative to wheel A.

To manage the angles of the wheels we can do this
1. Find the zero angle for each encoder
1. Use wheel A as the dominant angle, make wheels B and C use an offset to follow A when going straight
1. How can we turn wheel A and make sure wheels B and C follow suit? We tried the equation Wheel<sub>x angle</sub> = A<sub>angle</sub> + Wheel<sub>x offset</sub> and it won't work.

## Switching Between Modes
Like last year, lets keep track of the previous mode with a variable. Each drive mode will have a while loop, and at the beginning assign `previous_drive_mode` and `current_drive_mode` to the current mode. Before assigning anything, check their equality and if they are not equal orient the wheels properly before proceeding. We also shouldn't start moving until the wheels are in the correct position (like a circle for spin, straight for drive). We can read the magnetic encoder to ensure.

## For the Mode Drive
We can rely on two parameters, `speed` and `direction` from mission control. We would just write the speed to all three wheels and use the math discussed above and Colin's work to steer properly. Wheel A would be dominant and we would just move with A in front.

## For the Mode Spin
Angles of the wheels should be 120, we can spin at a constant speed until we have to stop for whatever reason.

## For the Mode Debug
Have the rover just be open to any input. This includes setting all wheels to a certain angle relative to A, assigning speed of wheels.

## Crab mode is dumb and we're not gonna figure it out right now
![crab](https://i.pinimg.com/originals/a2/24/c3/a224c3f6b5f3d5a7217c134b145c4307.jpg)

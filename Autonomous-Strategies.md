# Introduction #

To successfully compete during the 15-second autonomous period at the start of the match, the robot must be able to execute one of many possible tasks. The task to complete must be decided before the match start, after consultation with alliance and opposing-alliance members.

# Strategies to Implement #

In order of increasing complexity:

## 0. Stand Still ##
* Simplest strategy
* Event Sequence:
  * Wait for Teleop
* Must exist in case of hardware failure, as backup
* Zero possible points

## 1. Drive forward into Auto Zone ##
* Given starting location on field
* Event Sequence:
  * Drive forward some distance (measured by encoders)
  * Wait for Teleop
* Should not drive over scoring platform
* Perform action slowly, as to not slip wheels 

## 2. Drive forward, pushing Tote ##
* Given (alternate) starting location on field 
* Event Sequence:
  * Drive Forward some distance (measured by encoders)
  * Wait for Teleop
* Should not drive over scoring platform
* Will need to account for possible slippage due to backforce from tote

## 3. Carry single Recycling Container to Auto Zone ##
* Given starting position and elevator tabs already under lip of Recycling Container
* Event Sequence:
  * Command elevator up by ~three inches
  * Wait for elevators up
  * Drive forward some distance (measured by encoders)
  * Wait for Teleop
* Should not drive over scoring platform
* Action could possibly be combined with mode 2

## 4. Retrieve two Recycling Containers ##
* Given starting position near landfill
* Event Sequence:
  * Drive forward by some small distance
  * Command arms lowered
  * Wait for arms lowered and engaged in recycle bins
  * Drive in reverse some distance 
  * Wait for Teleop
* Shooting for Container set, not robot set

## 5. MegaHardThingWhereWeGetThreeTotes ##
* Given starting position, facing field left, with elevator positioned over first yellow tote
* Assume teammates are capable of clearing at least the right and middle recycle containers out of the way before we reach them
* Event Sequence:
  * Command elevator lowered by some small distance to pick up first tote
  * Wait for arms to lower and grasp first tote
  * Command elevator up high enough for first tote to clear second tote
  * Wait a brief time for tote to be lifted (might be zero)
    * Will also be used to account for making sure the first tote is lifted high enough by the time we reach the second tote.
    * Will also be used to delay forward motion until teammate has cleared away the rightmost recycle bin
  * Linearly ramp up forward speed from zero to high speed, so as not to drop tote
    * Ramp rate may be very sharp this first time, since there's only one tote on the stack 
  * Continue to drive forward at high speed while the elevator continues to lift
  * After X distance, drive forward at low speed until LIDAR reads proper distance for picking up second tote
  * Command elevator down to pick up second tote from ground
    * First tote should be stacked on top of it
  * Wait some time for elevator to engage second tote (now a two-tote stack)
  * 

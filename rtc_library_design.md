# Specification of **realtime clock** libraries.

Inventory of facilities of realtime clocks.

Basic clock related functionality:

  * get and set second, minute, hour
  * get and set day, day-of-month, year
  * get second of hour, second-of-day, minute-of-day, day-of-week, day-of-year
   
Possible additional functionality:
 
  * choice between 12-hour or 24-hour notation, and AM/PM signal
  * clock enable/disable, pause, calibrate
  * designation of clock output pin and its functionality
  * clock write protection
  * reading and writing memory of the realtime clock module
  * memory write protection
  * control of backup-battery charging (trickle control)
    
For realtime clocks with an alarm facility possibly:

  * get and set alarm day, day-of-month, year
  * alarm enable, disable
  * alarm output pin designation and functionality
  * alarm repeat interval, number of repetitions
    
To be able to support as many as possible variants of realtime clocks a
common library can manage only the most elementary values like hour, 
minute, second, year, month and day-of-month. Values which can be derived
from elementary values, like second-of-hour, second-of-day, minute-of-day,
day-of-week and day-of-year, can be supported by the common library too 
and need not be supported by the device specific libraries.
Other values and functionality of a realtime clock device must be part of 
the device specific library. 

Most realtime clock devices use bcd notation, so this may be the default
format used by the common functions. Binary formats could be convenient for 
different purposes and the conversion from bcd to binary and vice versa
could be part of the common library.

Although the common library is meant to be device independent it may contain
(in the future) some device specific pieces of code for efficiency or
maintenance reasons. To be able to handle this each device specific library
must identify itself, for example with a unique value of a constant RTC_HW. 
The following device specific values of RTC_HW could be recognised:

 *  PIC RTCC module       RTC_HW = 0000
 *  DS1302                RTC_HW = 1302
 *  DS1307                RTC_HW = 1307
 *  MCP7940 (variants)    RTC_HW = 7940 (variants: 7941,2,3, etc)
 *  PCF8563               RTC_HW = 8563 
 
Other values may be added later!  


# Implementation

All identifiers in rtc_common and device specific libraries start with 'rtc_'.
Identifiers not supposed to be accessed by user programs should end with an
underscore character.

Clock and date values returned to the user can use bcd or binary notation.
When both formats are available the identifiers should end with 
'_bcd' or '_bin'.

The common rtc library provides support for the following elementary entities,
implemented as pseudo variables:
 
 **bcd-format**       **bin-format**         **range**
 
 * rtc_second_bcd       rtc_second_bin         00..59
 * rtc_minute_bcd       rtc_minute_bin         00..59
 * rtc_hour_bcd         rtc_hour_bin           00..23                    
 * rtc_dayofmonth_bcd   rtc_dayofmonth_bin     01..31
 * rtc_month_bcd        rtc_month_bin          01..12
 * rtc_year_bcd         rtc_year_              00..99

We chose 24-hour notation: universal and easy for application programs 
to convert it for presentation purposes to 12-hour AM/PM notation.

Example of use in a user program:

   var byte my_second = rtc_second_bin
   
The rtc_common library returns the binary value of the actual second after
having obtained its (bcd) value from the realtime clock hardware via the
device specific library. 

Similarly the user program may specify:

   rtc_year_bcd = 0x15
   
In this case the common library invokes a write procedure of the device
specific library to set the year value of the realtime clock to (20)15.   

The following derived binary values are available (read only):

 * rtc_second_of_hour     1..3600
 * rtc_second_of_day      1..86400  
 * rtc_minute_of_day      1..1440
 * rtc_dayofweek          1..7    (1 is Sunday)
 * rtc_dayofyear          1..366
                        
The base-1 notation is arbitrarily chosen here!                   

The common library interfaces with the device specific libraries through
read and write procedures of which models are declared in the common
library. The device specific libraries should take care of matching
the values and formats of the hardware with the values and ranges in
the tables above!

It is recommended to use the common library as model for the implementation
of the additional functionality of the device specific libraries.
The use of pseudo variables in the device specific libries like the ones
used in the common library for date and time entities would be convenient.

Some additional functions and procedures are available in the common library: 

 * rtc_get_time_bcd(hh,mm,ss)
 * rtc_set_time_bcd(hh,mm,ss)
 * rtc_get_date_bcd(yy,mm,dd)
 * rtc_set_date_bcd(yy,mm,dd)

The common library contains also some conversion functions:

 * rtc_bcd2bin()  - bcd to binary conversion (byte)
 * rtc_bin2bcd()  - binary to bcd conversion (byte)
 * rtc_mult60()   - multiplication by 60
    
These procedures are available to the device specific library and the user.

Based on the value of RTC_HW specified in a device specific libary the 
common library will define a constant string identifying the device specific
library, as follows: 

 * const byte RTC_ID[] = "RTCC"  
 * const byte RTC_ID[] = "MCP7940"
 * const byte RTC_ID[] = "DS1307"
 * const byte RTC_ID[] = "8563"
 * const byte RTC_ID[] = "DS1302"
        
An error message will be issued when RTC_HW is not specified or has
an unrecognised value!    
     


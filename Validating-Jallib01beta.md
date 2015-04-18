#summary This page show the validation results to create jallib 0.1beta release.
#labels Phase-QA,Deprecated

Instead of a "OK/KO" voting system, I've taken the voting system from Apache (http://www.apache.org/foundation/voting.html). This helps expressing more than a binary opinion, which often not the case. Here are the rules (inspired from this page):

"""

The in-between values are indicative of how strongly the voting individual feels. Here are some examples of fractional votes and ways in which they might be intended and interpreted:


<table>
  <tr><td>-1</td><td>I really don't like this, but I'm not going to stand in the way if everyone else wants to go ahead with it.</td></tr>
  <tr><td>0</td><td>I don't have any opinion on this...</td></tr>
  <tr><td>+1</td><td>I've used it, don't feel strongly about it, but I'm okey with this. Or, I did not use it, but I like the way it's designed.</td></tr>
  <tr><td>+2</td><td>I've used it, this is cool !</td></tr>
  <tr><td>+3</td><td>I've used it many times. Wow! I like this! Amazing !</td></tr>
</table>

"""


Because "practicality beats purity", people who have used to the library have more power: they can vote from -1 to +3. The unlucky ones who did not used the library can vote from -1 to +1, mainly according to the way the library is designed.

There's also no veto vote, so the majority wins :) Ideally, absolute majority is the goal. When there's a negative vote, we have to discuss to better know we all have understood the problem. The jallib group is here to help: put a "validate" or the the like in the subject, so we all know what this is about. 

There is no dedicated section about device files. When they are involved in a sample, they are validated. The more they are involved in samples, the more they are tested, the more we are confident about them. So, once vote is done, we'll extract device files involved in all validated files.

Once the vote is done, all files which are **positive** (majority agree, score > 0) goes to the "validated" map (move ?, copy ?)

Finally, before voting, every jal file must first fulfill the [[Validation Process|validation process]] (3 criteria)

----

# Validating "include" files

<table>
  <tr><td>**include file**</td><td>Rob</td><td>Eur</td><td>Joep</td><td>Seb</td><td>*Total*</td></tr>
  <tr><td>external/lcd/lcd_st7036.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>external/lcd/lcd_hd44780_4.jal</td><td>2</td><td>2</td><td>2</td><td></td><td></td></tr>
  <tr><td>external/temperature/temp_tc77.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>external/keyboard/keyboard.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>external/rtc/rtc_ds1302.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>external/co2/t6603_co2.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>jal/delay_any_mc.jal</td><td>2</td><td>2</td><td>3</td><td>3</td><td></td></tr>
  <tr><td>jal/print.jal</td><td>3</td><td>3</td><td>3</td><td>3</td><td></td></tr>
  <tr><td>jal/format.jal</td><td>2</td><td>2</td><td>2</td><td>2</td><td></td></tr>
  <tr><td>peripheral/data_eeprom/pic_data_eeprom.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_common.jal</td><td></td><td></td><td></td><td>3</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_ccp1.jal</td><td></td><td></td><td></td><td>3</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_ccp2.jal</td><td></td><td></td><td></td><td>1</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_ccp3.jal</td><td></td><td></td><td></td><td>1</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_ccp4.jal</td><td></td><td></td><td></td><td>1</td><td></td></tr>
  <tr><td>peripheral/pwm/pwm_ccp5.jal</td><td></td><td></td><td></td><td>1</td><td></td></tr>
  <tr><td>peripheral/adc/adc_hardware.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>peripheral/i2c/i2c_hardware.jal</td><td></td><td></td><td>2</td><td>1</td><td></td></tr>
  <tr><td>peripheral/i2c/i2c_software.jal</td><td></td><td></td><td>2</td><td>1</td><td></td></tr>
  <tr><td>peripheral/usart/serial_hardware.jal</td><td></td><td>3</td><td>3</td><td>3</td><td></td></tr>
  <tr><td>peripheral/usart/serial_software.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>peripheral/usart/serial_hw_int_cts.jal</td><td>2</td><td></td><td></td><td>2</td><td></td></tr>
</table>

----

# Validating "samples" and "tests" files

Note:
   Tests aren't listed here, because they aren't enough mature, still need work (but Work In Progress...)

Remember: a sample, to be validated, must be manually tested succesfully.

## Blink files

<table>
  <tr><td>blink files</td><td>Rob</td><td>Eur</td><td>Joep</td><td>Seb</td><td>_Total</td></tr>
  <tr><td>10f206.jal/b10f206.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>10f222.jal/b10f222.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f509.jal/b12f509.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f510.jal/b12f510.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f629.jal/b12f629.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f635.jal/b12f635.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f675.jal/b12f675.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12f683.jal/b12f683.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>12hv615.jal/b12hv615.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f505.jal/b16f505.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f506.jal/b16f506.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f526.jal/b16f526.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f54.jal/b16f54.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f57.jal/b16f57.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f610.jal/b16f610.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f627.jal/b16f627.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f628.jal/b16f628.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f628a.jal/b16f628a.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f630.jal/b16f630.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f631.jal/b16f631.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f636.jal/b16f636.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f648a.jal/b16f648a.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f676.jal/b16f676.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f677.jal/b16f677.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f684.jal/b16f684.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f685.jal/b16f685.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f687.jal/b16f687.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f688.jal/b16f688.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f689.jal/b16f689.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f690.jal/b16f690.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f72.jal/b16f72.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f726.jal/b16f726.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f727.jal/b16f727.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f73.jal/b16f73.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f767.jal/b16f767.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f77.jal/b16F77.jal</td><td></td><td></td><td>2</td><td></td><td></td></tr>
  <tr><td>16f777.jal/b16f777.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f785.jal/b16f785.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f818.jal/b16f818.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f819.jal/b16f819.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f870.jal/b16f870.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f873.jal/b16f873.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f873a.jal/b16f873a.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f876a.jal/b16f876a.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877.jal/b16f877.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f877a.jal/b16f877a.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f88.jal/b16f88.jal</td><td>2</td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>16f882.jal/b16f882.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f883.jal/b16f883.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f886.jal/b16f886.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f916.jal/b16f916.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f917.jal/b16f917.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16hv785.jal/b16hv785.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16lf726.jal/b16lf726.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f1230.jal/b18f1230.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f1320.jal/b18f1320.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f1330.jal/b18f1330.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2320.jal/b18f2320.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f242.jal/b18f242.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2423.jal/b18f2423.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2455.jal/b18f2455.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f248.jal/b18f248.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2480.jal/b18f2480.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f24k20.jal/b18f24k20.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2539.jal/b18f2539.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2550.jal/b18f2550.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2553.jal/b18f2553.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f258.jal/b18f258.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2620.jal/b18f2620.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f2685.jal/b18f2685.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f452.jal/b18f452.jal</td><td>2</td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>18f4550.jal/b18f4550.jal</td><td></td><td>-1</td><td></td><td></td><td></td></tr>
  <tr><td>18f458.jal/b18f458.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f4620.jal/b18f4620.jal</td><td>2</td><td>-1</td><td></td><td></td><td></td></tr>
  <tr><td>18f4682.jal/b18f4682.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f4685.jal/b18f4685.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>18f6310.jal/b18f6310.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
</table>


## Sample files

<table>
  <tr><td>**samples file**</td><td>Rob</td><td>Eur</td><td>Joep</td><td>Seb</td><td>*Total*</td></tr>
  <tr><td>16f690/hello_world_lcd.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f819/hello_world_lcd.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f876a/test_tc77.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f877/lcd_hd44780_tmp_4_line.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877/lcd_hd44780_tmp_8_line.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877/lcd_st7036.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877/rtc_ds1302.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877a/hello_world_lcd.jal</td><td></td><td>2</td><td>2</td><td></td><td></td></tr>
  <tr><td>16f877a/lcd_format.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877a/test_display_hd44780_4_line.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877a/keyboard_lcd.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f877a/test_display_hd44780_8_line.jal</td><td></td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f877a/pwm_led.jal</td><td></td><td></td><td>2</td><td></td><td></td></tr>
  <tr><td>16f877a/print_serial_numbers.jal</td><td></td><td></td><td>2</td><td></td><td></td></tr>
  <tr><td>16f877a/read_co2_t6603.jal</td><td></td><td>2</td><td></td><td></td><td></td></tr>
  <tr><td>16f88/adc_lowres.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>16f88/delay_basic.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>16f88/hello_world_lcd.jal</td><td>2</td><td></td><td></td><td></td><td></td></tr>
  <tr><td>16f88/print_serial_numbers.jal</td><td></td><td></td><td>2</td><td>2</td><td></td></tr>
  <tr><td>16f88/pwm_sound.jal</td><td></td><td></td><td></td><td>3</td><td></td></tr>
  <tr><td>16f88/pwm_led_highres.jal</td><td></td><td></td><td>2</td><td>2</td><td></td></tr>
  <tr><td>16f88/pwm_led.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>16f88/remember_me.jal</td><td></td><td></td><td></td><td>2</td><td></td></tr>
  <tr><td>16f88/serial_hw_echo.jal</td><td>2</td><td></td><td>2</td><td>3</td><td></td></tr>
  <tr><td>16f88/serial_sw_echo.jal</td><td></td><td></td><td></td><td>3</td><td></td></tr>
  <tr><td>16f88/serial_hw_int_cts_echo.jal</td><td>2</td><td></td><td></td><td>2</td><td></td></tr>
</table>
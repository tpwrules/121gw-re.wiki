This page contains information about the hardware features of the 121GW.

## Main Processor
* STM32L152ZDT6 ARM Cortex-M3, LQFP144 package
* 48KB RAM, 384KB ROM, 12KB EEPROM
* xx MHz (will prob need to know option bytes and read code more to get this. also it gets switched during SD access in `log_try_flush_samples_from_eeprom()`)

## Measurement Frontend
* Hycon HY3131 multimeter frontend
    * 4.9152MHz crystal, used as frequency reference. Can be calibrated in software.
* some true RMS chip

## Additional
* RTC: ????
    * 32.768KHz watch crystal
    * CR???? backup battery
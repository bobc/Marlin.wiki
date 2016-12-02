# Guidelines for adding a new HAL target

## Edit HAL/HAL.h and HAL/HAL_spi_pins h to add your target. 

If the target uses an Arduino compatible core, use a define like ARDUINO_ARCH_target. If the HAL is a direct port to the target CPU, use a define like ARCH_target.

## Create folder HAL/HAL_target

Implement the required macros, functions etc in HAL/HAL_target/ either by macro definition in HAL_target/HAL_target.h, or code in modules. It is suggested that a suffix "_target" should be used to avoid name collisions.

Code in HAL modules (c or cpp) MUST have a wrapper consisting of #ifdef ARCH_target .. #endif, because Arduino IDE and others will compile all files found under the root. There is no way to exclude files from the build.




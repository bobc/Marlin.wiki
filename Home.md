# Guidelines for adding a new HAL target

## Edit HAL/HAL.h and HAL/HAL_spi_pins.h to add your target. 

If the target uses an Arduino compatible core, use a macro name like ARDUINO_ARCH_target. If the HAL is a direct port to the target CPU, use a macro name like ARCH_target.

A "target" should encompass CPUs that have a high degree of register compatibility. Close variants can be handled by #if statements within your HAL code, but should be invisible to the application.

The macro must be defined by whatever build environment is used to build the target.

Examples ARDUINO_ARCH_SAM, ARCH_STM32F4

## Create folder HAL/HAL_target

Implement the required macros, functions etc in HAL/HAL_target/ either by macro definition in HAL_target/HAL_target.h, or code in modules. It is suggested that a suffix "_target" should be used to avoid name collisions.

Code in HAL modules (c or cpp) MUST have a wrapper consisting of #ifdef ARCH_target .. #endif, because Arduino IDE and others will compile all files found under the root. There is no way to exclude files from the build.

A HAL that uses an Arduino core can assume that the user has installed the appropriate core into their build environment.

A HAL that is a direct port to a CPU should be self-contained and include all the code necessary to build for that target.

NB Important : any code submitted for inclusion in Marlin should be GPL or GPL compatible. A lot of code provided by manufacturers is not compatible with Free Software. For example, restrictions such as "may only be used on chips sold by manufacturer XXX" or "may not be used for commercial purposes without permission" are not compatible with Free Software.


https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=100721  
https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=98400  
브로드컴 BCM2836 데이터시트 공개(존재여부)에 대해 오가는 얘기를 읽고,

https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=81922&p=714838&hilit=Raspberry%2bPi%2b2%2bModel%2bB%2bschematic  
RPi2 회로도는 공개되어 있지 않고 공개 계획도 없으며 RPi가 오픈소스 하드웨어 프로젝트였던 적이 없다고 하는 글을 보고나니 RPi 구매욕구가 사라지네요. 예전에 ARMv7 프로세서 하나를 선정하려고 벤더 몇군데를 살펴보았는데 NDA 맺지 않아도 되는 곳은 Freescale 뿐이었던 것 같아요.

https://www.raspberrypi.org/documentation/hardware/raspberrypi/schematics/README.md  
하드웨어 관련 자료를 위 링크에 모아놨는데, BCM2835>Peripheral specification 외에는 그닥 유용해보이지 않아요. 회로도도 전체회로가 아니라 전원과 외부 I/O 쪽만 공개해두었구요(물론 그정도로 충분하다고 할 수 있겠지만요).

제가 정리한 RPi2의 부트 시퀀스는 다음과 같습니다:

전원인가시 ARM core는 off된 상태로 GPU에서 부팅이 시작된다.
=> raspberry pi h/w 적으로 power on시 arm core는 off된 상태, GPU core on

1. 첫번째 부트로더는 RPi 생산시 SoC ROM에 프로그램된 것으로 사용자가 프로그램할 수 없다. 첫번째 부트로더는 SD카드의 FAT32 부트 파티션을 마운트해 다음 단계의 부트로더를(bootcode.bin) 읽는 역할을 한다.
=> SoC ROM 프로그램된 것 : 일반적으로 ROM boot code라 함.

2. 다음 단계의(두번째) 부트로더는 bootcode.bin이다. 첫번째 부트로더는 ARM core와 램을 초기화하지 않기 때문에 두번째 부트로더는 GPU의 128K 4-way set associative L2 cache에 로드되어 GPU에서 실행된다. 두번째 부트로더는 램을 활성화하고 SD카드로부터 GPU 펌웨어를(start.elf) 읽어들인다.

3. 세번째 부트로더인 start.elf는 GPU 펌웨어이다. 일종의 BIOS라고 할 수 있다(하지만, 단순한 펌웨어가 아니라 VideoCore OS라는 사유 소프트웨어이다(소스 공개됨). 리눅스는 mailbox messaging system을 사용하여 VCOS와 통신한다). GPU와 ARM core에서 사용하는 RAM을 배타적으로 할당하고(GPU와 CPU사이에 MMU가 동작, ARM core의 물리주소는 VideoCore에서 다른 주소에 맵핑된다고?) 디바이스의 각종 주파수와 같은 하드웨어 제어 설정(ARM core 깨우는 작업)을 한다.
=> 각종 주파수와 같은 하드웨어 제어 설정 : 주파수란 말은 board가 인간에 비유될 때 심장박동을 넣어주는 것이라고 보면 됩니다.
   즉, clock이란 말을 보통 쓰게 되며 cpu core 및 각 peri I/O 처리를 위해 clock 기준으로 동작 처리 함.
   clock이 높을 수록 수행능력은 빨라지게 되는 것이지요.

4. 그리고 마지막으로 kernel.img를 로드하고(0x8000번지에 로드됨) ARM core를 깨운다. 그러면 ARM core는 kernel.img의 명령을 실행하기 시작한다.
=> 지난번 최재원씨가 raspberry pi에 대해 hypmode을 설정하여 동작구현을 확인 및 시연을 한적이 있는데..
   hypmode 설정하는 코드를 확인해보니 이 또한 kernel.img을 0x8000에 이미지 start address로 loading합니다.
   소스 코드 발췌
/*! @brief <enable hyp mode assembler source code , 필요한 부분 발췌 >
 * 
*/
//! start code (included register vector code) 생략
	mov	r4, #0x8000
	mrc     p15, 0, r0, c0, c0, 5
	ubfx    r0, r0, #0, #2
	cmp     r0, #0
	beq     9f
//! ...중략...
9:
	mov	r0, #0
	ldr	r1, =3138		@ BCM2708 machine id
	ldr	r2, =0x100		@ ATAGS
	bx	r4
//! 코드 마지막 부분 생략

RPi2의 물리적 메모리의 위치는 현철씨가 말씀하셨듯 0번지가 맞구요, 압축된 커널 이미지가 실제로 올라가는 메모리 주소는 `0x8000`이 됩니다. 추가적으로 I/O의 베이스 어드레스는 `0x3f000000` 이구요.
=> I/O memory map info
#define BCM2708_SDRAM_BASE           0x00000000
/*
 *  Logic expansion modules
 *
 */

/* ------------------------------------------------------------------------
 *  BCM2708 ARMCTRL Registers
 * ------------------------------------------------------------------------
 */

#define HW_REGISTER_RW(addr) (addr)
#define HW_REGISTER_RO(addr) (addr)

#include "arm_control.h"
#undef ARM_BASE

/*
 * Definitions and addresses for the ARM CONTROL logic
 * This file is manually generated.
 */
#define BCM2708_PERI_BASE        0x3F000000
#define IC0_BASE                 (BCM2708_PERI_BASE + 0x2000)
#define ST_BASE                  (BCM2708_PERI_BASE + 0x3000)   /* System Timer */
#define MPHI_BASE		(BCM2708_PERI_BASE + 0x6000)	/* Message -based Parallel Host Interface */
#define DMA_BASE		        (BCM2708_PERI_BASE + 0x7000)	/* DMA controller */
#define ARM_BASE                 (BCM2708_PERI_BASE + 0xB000)	 /* BCM2708 ARM control block */
#define PM_BASE			(BCM2708_PERI_BASE + 0x100000) /* Power Management, Reset controller and Watchdog registers */
#define PCM_CLOCK_BASE           (BCM2708_PERI_BASE + 0x101098) /* PCM Clock */
#define RNG_BASE                 (BCM2708_PERI_BASE + 0x104000) /* Hardware RNG */
#define GPIO_BASE                (BCM2708_PERI_BASE + 0x200000) /* GPIO */
#define UART0_BASE               (BCM2708_PERI_BASE + 0x201000)	/* Uart 0 */
#define MMCI0_BASE               (BCM2708_PERI_BASE + 0x202000) /* MMC interface */
#define I2S_BASE                 (BCM2708_PERI_BASE + 0x203000) /* I2S */
#define SPI0_BASE		 (BCM2708_PERI_BASE + 0x204000) /* SPI0 */
#define BSC0_BASE		 (BCM2708_PERI_BASE + 0x205000) /* BSC0 I2C/TWI */
#define UART1_BASE               (BCM2708_PERI_BASE + 0x215000) /* Uart 1 */
#define EMMC_BASE                (BCM2708_PERI_BASE + 0x300000) /* eMMC interface */
#define SMI_BASE		        (BCM2708_PERI_BASE + 0x600000) /* SMI */
#define BSC1_BASE		 (BCM2708_PERI_BASE + 0x804000) /* BSC1 I2C/TWI */
#define USB_BASE                 (BCM2708_PERI_BASE + 0x980000) /* DTC_OTG USB controller */
#define MCORE_BASE               (BCM2708_PERI_BASE + 0x0000)   /* Fake frame buffer device (actually the multicore sync block*/
#define ARMCTRL_BASE             (ARM_BASE + 0x000)
#define ARMCTRL_IC_BASE          (ARM_BASE + 0x200)           /* ARM interrupt controller */
#define ARMCTRL_TIMER0_1_BASE    (ARM_BASE + 0x400)           /* Timer 0 and 1 */
#define ARMCTRL_0_SBM_BASE       (ARM_BASE + 0x800)           /* User 0 (ARM)'s Semaphores Doorbells and Mailboxes */
#define ARMCTRL_0_BELL_BASE      (ARMCTRL_0_SBM_BASE + 0x40)  /* User 0 (ARM)'s Doorbell */
#define ARMCTRL_0_MAIL0_BASE     (ARMCTRL_0_SBM_BASE + 0x80)  /* User 0 (ARM)'s Mailbox 0 */

아래는 유용한 정보만 추려봤어요.

RPi 로우레벨 자료가 잔뜩 모아져 있어요:  
https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=72260

ARM linux 부팅에 관한 글인데 5번째 섹션은 현재 우리 단계에 읽어볼만 한 것 같아요. 짧아요:
http://www.simtec.co.uk/products/SWLINUX/files/booting_article.html

x86 기준 리눅스 커널 분석 문서이구요:
https://github.com/0xAX/linux-insides
https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=100721  
https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=98400  
브로드컴 BCM2836 데이터시트 공개(존재여부)에 대해 오가는 얘기를 읽고,

https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=81922&p=714838&hilit=Raspberry%2bPi%2b2%2bModel%2bB%2bschematic  
RPi2 회로도는 공개되어 있지 않고 공개 계획도 없으며 RPi가 오픈소스 하드웨어 프로젝트였던 적이 없다고 하는 글을 보고나니 RPi 구매욕구가 사라지네요. 예전에 ARMv7 프로세서 하나를 선정하려고 벤더 몇군데를 살펴보았는데 NDA 맺지 않아도 되는 곳은 Freescale 뿐이었던 것 같아요.

https://www.raspberrypi.org/documentation/hardware/raspberrypi/schematics/README.md  
하드웨어 관련 자료를 위 링크에 모아놨는데, BCM2835>Peripheral specification 외에는 그닥 유용해보이지 않아요. 회로도도 전체회로가 아니라 전원과 외부 I/O 쪽만 공개해두었구요(물론 그정도로 충분하다고 할 수 있겠지만요).

제가 정리한 RPi2의 부트 시퀀스는 다음과 같습니다:

전원인가시 ARM core는 off된 상태로 GPU에서 부팅이 시작된다.

1. 첫번째 부트로더는 RPi 생산시 SoC ROM에 프로그램된 것으로 사용자가 프로그램할 수 없다. 첫번째 부트로더는 SD카드의 FAT32 부트 파티션을 마운트해 다음 단계의 부트로더를(bootcode.bin) 읽는 역할을 한다.

2. 다음 단계의(두번째) 부트로더는 bootcode.bin이다. 첫번째 부트로더는 ARM core와 램을 초기화하지 않기 때문에 두번째 부트로더는 GPU의 128K 4-way set associative L2 cache에 로드되어 GPU에서 실행된다. 두번째 부트로더는 램을 활성화하고 SD카드로부터 GPU 펌웨어를(start.elf) 읽어들인다.

3. 세번째 부트로더인 start.elf는 GPU 펌웨어이다. 일종의 BIOS라고 할 수 있다(하지만, 단순한 펌웨어가 아니라 VideoCore OS라는 사유 소프트웨어이다(소스 공개됨). 리눅스는 mailbox messaging system을 사용하여 VCOS와 통신한다). GPU와 ARM core에서 사용하는 RAM을 배타적으로 할당하고(GPU와 CPU사이에 MMU가 동작, ARM core의 물리주소는 VideoCore에서 다른 주소에 맵핑된다고?) 디바이스의 각종 주파수와 같은 하드웨어 제어 설정(ARM core 깨우는 작업)을 한다.

4. 그리고 마지막으로 kernel.img를 로드하고(0x8000번지에 로드됨) ARM core를 깨운다. 그러면 ARM core는 kernel.img의 명령을 실행하기 시작한다.

RPi2의 물리적 메모리의 위치는 현철씨가 말씀하셨듯 0번지가 맞구요, 압축된 커널 이미지가 실제로 올라가는 메모리 주소는 `0x8000`이 됩니다. 추가적으로 I/O의 베이스 어드레스는 `0x3f000000` 이구요.

아래는 유용한 정보만 추려봤어요.

RPi 로우레벨 자료가 잔뜩 모아져 있어요:  
https://www.raspberrypi.org/forums/viewtopic.php?f=72&t=72260

ARM linux 부팅에 관한 글인데 5번째 섹션은 현재 우리 단계에 읽어볼만 한 것 같아요. 짧아요:
http://www.simtec.co.uk/products/SWLINUX/files/booting_article.html

x86 기준 리눅스 커널 분석 문서이구요:
https://github.com/0xAX/linux-insides
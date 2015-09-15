__armv7_mmu_cache_on 레이블에 있는 코드중에 cp15를 이용한 barrier operation을 사용하고 있었습니다.
하지만 architecture reference manual과 arm 공식 페이지에서는 armv7에서 cp15의 barrier operation을 사용하는 것을 deprecated 한다고 되어 있고, arm의 barrier instructions를 사용하라고 되어 있습니다.
http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.faqs/ka14041.html

그리고 아래 코드처럼 r0를 mcr로 저장 후, mrc로 r0에 읽어 이것을 다시 0으로 초기화 한 뒤 barrier operation 하는 코드가 있는데 이 코드의 의도 역시 궁금했습니다.

    __armv7_mmu_cache_on:
    ...
    mcr p15, 0, r0, c1, c0, 0 @ load control register
    mrc p15, 0, r0, c1, c0, 0 @ and read it back
    mov r0, #0
    mcr p15, 0, r0, c7, c5, 4 @ ISB

그래서 github linux repository에서 해당 코드를 처음 commit한 log (https://github.com/torvalds/linux/commit/7d09e85448dfa78e3e58186c934449aaf6d49b50) 를 찾아서 작성자분에게 email을 보내서 물어보았는데 하루 만에 답변을 주셨네요~ 무려 8년 전에 작성한 코드였는데 linux contributor의 실력도 실력이지만, 프로그래머로서 배울점도 많은 것 같다는 생각이 들었습니다.

결론을 요약하면 아래와 같습니다.

armv7에서 cp15 barrier operation이 deprecated 되었다고 해도, 이미 사용하는 legacy code(for example, android)가 많이 있어서 앞으로도 완전히 배제할 순 없을 것이다. 그리고 __armv7_mmu_cache_on 레이블은 armv7 뿐만 아니라, armv6 에서도 이부분으로 진입할 수 있다(이 부분은 전혀 예상치 못했었네요).

mcr, mrc, mov, mcr barrier instructions은 isb 하나로 대체할 수 있을 것이다. virtualization 그리고 mmu instruction에 trap을 발생시키지 않는 한 성능상 크게 이슈는 없을 것이다.

아래는 메일 회신받은 내용 입니다.

> Hi Jaewon,
> 
> Please see my comments below.
> 
> On Sun, Sep 13, 2015 at 02:52:43PM +0900, Jaewon Choi wrote:
> > I'm studying for linux kernel based on armv7 and now analyzing head.S line by
> > line.
> > There are some barrier instructions in linux/arch/arm/boot/compress/head.S and
> > I found the initial commit on it is from you.
> > The github link is as follows https://github.com/torvalds/linux/commit/7d09e85448dfa78e3e58186c934449aaf6d49b50
> > I know it was written approximately 8 years ago. However, the code works very
> > well until now.
> 
> My first question - did you encounter any problem with it? Or it still
> works fine?
> 
> > My question is that,
> > Firstly, the cp15 equivalent barrier operation are deprecated in armv7 as
> > stated in
> > http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.faqs/ka14041.html
> > and armv7 architecture reference manual too.
> > They said that 'CP15 equivalent barrier instructions available in ARMv6 are
> > deprecated in ARMv7. Therefore, if possible, it is recommended that any code
> > that uses there instructions is migrated to use the new barrier described above
> > instead.'
> > Is there any reason you should use cp15 barrier instructions? maybe it is not
> > deprecated at that time?
> 
> They have indeed been deprecated in ARMv7, however they should still
> work. The reason we keep them in compressed/head.S is because this code
> may be called on ARMv6 CPUs. The detection is simply done based on the
> new CPUID format which is true for all the recent ARMv6 CPUs
> (ARM11MPCore, ARM1176). So, yes, the function is improperly called
> __armv7_mmu_cache_on. It was true initially since only ARMv7 CPUs had
> the new CPUID format, however the hardware people found this feature
> useful and implemented it in subsequent ARMv6 CPUs.
> 
> Anyway, even if ARM officially recommends to use the new barrier
> instructions, I don't think they'll go away any time soon. Especially
> for user space, there are many old Android applications that still use
> them.
> 
> > Secondly, what is the meaning of mrc right after mcr instruction, clearing it
> > by mov and isb again.
> > Is it for a kind of guard code to guarantee the cp15 register was set really
> > what you want it to be?
> > How do you think about that mrc, mov and mcr(cp15 isb) instructions can be
> > replaced by isb instruction supported by arm?

> > __armv7_mmu_cache_on:

> > ...

> > mcr p15, 0, r0, c1, c0, 0 @ load control register

> > mrc p15, 0, r0, c1, c0, 0 @ and read it back

> > mov r0, #0

> > mcr p15, 0, r0, c7, c5, 4 @ ISB

> 
> An ISB is enough, at least for ARMv6/v7 CPUs. I think I just copied that
> code from the arch/arm/kernel/head.S __turn_mmu_on where it does the
> same thing. The latter was probably needed on some older CPUs and we
> just carried it into newer routines. It's harmless anyway and not a
> performance impact (maybe slightly more visible if you use
> virtualisation and trap all the accesses to the MMU registers).
> 
> 
> 
> --
> Catalin
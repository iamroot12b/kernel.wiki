head.S restart label 분석중인 내용 ppt와 pdf로 각각 올렸습니다.

[linux_head.S_restart(pdf)](https://github.com/iamroot12b/kernel/blob/master/arch/arm/boot/compressed/linux_head.S_restart.pdf)

[linux_head.S_restart(ppt)](https://github.com/iamroot12b/kernel/blob/master/arch/arm/boot/compressed/linux_head.S_restart.pptx)

----

ppt를 보니 확실히 이해가 잘가네요. 덕분에 한방에 정리된 것 같아요. 감사합니다! 

어제 처음 봤을 때는 여전히 22번째 슬라이드의 `r9 + r4` 위치가 기존 이미지(head.o + misc.o + piggy.o)를 덮지 않을거라는 가정이 좀 무책임한 게 아닌가 생각했어요. 왜냐하면 압축 풀린 이미지의 크기가 head.o + misc.o + piggy.o + 알파 영역에 겹치지 않기 위해서는 최소한의 압축률이 보장되어야 하는데(복사될 head.o(베이스) 위치가 이미 할당된 영역들에 겹치지 않도록), 그렇게 설계했을까 의문이 들더라고요. 압축되지 않은 이미지의 크기는 piggy.gz 위의 스택 및 그외 영역을 포함하지 않고 head.o 와 misc.o 그리고 decompress.o 와 같은 기타 오브젝트도 포함하지 않으니까 16K+64K+4K+a를 압축률에 빚진 셈인데 '압축률이 그렇게 좋아?'라는 생각이 들었습니다. 그런데 압축된 piggy의 크기가 4MB가량되니 문제가 없을 것 같다는 생각이 아침에 다시 보고 드네요. 바이트가 아쉬운 소형 임베디드 쪽 프로그래밍을 하다보니 저의 스케일이 작아졌나봐요.

piggy.gz의 압축되지 않은 파일사이즈를 확인해보려고 덤프파일을 보니까 `3a267c:   Address 0x00000000003a267c is out of bounds.` 라고 나옵니다. ~~빌드후 생성되는 `arch/arm/boot/Image` 파일 사이즈를 아시는 분 계시면 좀 알려주세요.~~ issue [#11](../issues/11) 에서 재원씨가 알려주신걸 깜빡하고 있었습니다! 34MB

```
arch/arm/boot/compressed/Makefile:
187 $(obj)/vmlinux: $(obj)/vmlinux.lds $(obj)/$(HEAD) $(obj)/piggy.$(suffix_y).o \
188             $(addprefix $(obj)/, $(OBJS)) $(lib1funcs) $(ashldi3) \
189             $(bswapsdi2) FORCE
190     @$(check_for_multiple_zreladdr)
191     $(call if_changed,ld)
192     @$(check_for_bad_syms)
193     
194 $(obj)/piggy.$(suffix_y): $(obj)/../Image FORCE
195     $(call if_changed,$(suffix_y))
196     
197 $(obj)/piggy.$(suffix_y).o:  $(obj)/piggy.$(suffix_y) FORCE

arch/arm/boot/Makefile:
47 $(obj)/Image: vmlinux FORCE
48      $(call if_changed,objcopy)
49      @$(kecho) '  Kernel: $@ is ready'
```

나머지는 마이너한 것들입니다. 

26번째 슬라이드: ~~256바이트로 정렬하는 이유는? (아마도 압출풀 때의 블럭 크기?)~~ ALIGN256(reloc_code_end - restart)만큼 띄우는 이유는?

> linux commit message를 봐도 잘 이해가 안되네요;; 코드를 덮어쓸 가능성이 있다는것 같은데. 원문은 아래와 같습니다.
>
> If the zImage load address is slightly below the relocation address,
> there is a risk for the copied data to overwrite the copy loop or
> cache flush code that the relocation process requires.  Always
> bump the relocation address by the size of that code to avoid this
> issue. (https://github.com/torvalds/linux/commit/adcc25915b98e5752d51d66774ec4a61e50af3c5)

>> 압축되지 않은 이미지 사이즈만큼 영역을 할당해두었지만 위와 같이 완충지대 없이 막상 풀기 시작하면 alignment와 같은 문제로 relocation 코드를 살짝 덮어 쓸 가능성이 있을 것 같긴 한데, 주석에서 '옵셋이 작을경우'라는 단서가 달려서 이게 아닌가 라는 의심이 드네요.

28번째 슬라이드: 하위 31비트를 클리어하는 이유는 캐시 라인에 맞춰 연산의 효율을 높이기 위함이 아닐까요? 

31번째 슬라이드: 역시 캐시활용 최적화 언급하면 좋을듯. 

> 저도 캐시라인을 고려한 align일 것 같다고 생각합니다. head.S를 보면 armv4부터 cache가 있으니 재배치 할때 효율적일 것 같습니다.

38번째 슬라이드: cmp와 bhi명령 사이에 stmdb 명령을 넣은 이유는? ldmdb -> stmdb -> cmp -> bhi

> 저도 의문이 드는 코드이긴한데요. 추측으로는 out-of-order processing을 고려한 코드이지 않을까요? out-of-order processing을 지원하는 core라면 ldmdb -> stmdb -> cmp -> bhi 순서로 instruction 이 있다고 하더라도 ldmdb와 stmdb 사이에 dependency가 없는 cmp 연산을 먼저 처리할 수 있지만, head.S의 restart label은 out-of-order를 지원하지 않는 core도 진입하는 코드라서 dependency가 없는 cmp를 stmdb보다 먼저 처리하는 것 같습니다.

>> 저도 ordering 문제라고 생각합니다. 그리고 다시 한번 감사드려야 할 것 같아요. 정리해주신 ppt 덕분에 분석이 훨씬 용이진 걸 확실히 실감합니다. 앞부분의 assumtion이나 notation을 보면서 사고의 정밀함에 대해서도 한번 생각해보게 되었구요. 수고하셨습니다!

위키를 어떤식으로 활용하면 좋을지 잘 모르겠어서 하단에 그냥 붙입니다. 부적절하다면 수정해주시거나 삭제해주세요.

> 저도 wiki에 작성하긴 했는데 issues로 만들걸 그랬나봐요~ 댓글 형식으로 나눠져 있지 않아서 한눈에 보기가 쉽지는 않네요~
이건 다음 스터디때 같이 얘기해보는 것도 좋을 것 같아요.
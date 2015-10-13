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

28번째 슬라이드: 하위 31비트를 클리어하는 이유는 캐시 라인에 맞춰 연산의 효율을 높이기 위함이 아닐까요? 

31번째 슬라이드: 역시 캐시활용 최적화 언급하면 좋을듯. 

38번째 슬라이드: cmp와 bhi명령 사이에 stmdb 명령을 넣은 이유는? ldmdb -> stmdb -> cmp -> bhi

위키를 어떤식으로 활용하면 좋을지 잘 모르겠어서 하단에 그냥 붙입니다. 부적절하다면 수정해주시거나 삭제해주세요.
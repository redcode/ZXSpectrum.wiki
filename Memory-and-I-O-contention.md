
| Assembly | T-states | Prefix M1 | M1 | M2 | M3 | M4 | M5 |
| -------- | -------- | --------- | -- | -- | -- | -- | -- |
| <code>ld&nbsp;J,K</code> | 4 | | f(pc) | | | | |
| <code>ld&nbsp;O,P</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>ld&nbsp;J,BYTE</code> | 43 | | f(pc) | a(pc+1) | | | |
| <code>ld&nbsp;O,BYTE</code> | 443 | f(pc) | f(pc+1) | a(pc+2) | | | |
| <code>ld&nbsp;J,(hl)</code> | 43 | | f(pc) | r(hl) | | | |
| <code>ld&nbsp;J,(XY+OFFSET)</code> | 44353 | f(pc) | f(pc+1) | a(pc+2) | %:5 | r(EA) | |
| <code>ld&nbsp;(hl),K</code> | 43 | | f(pc) | w(hl) | | | |
| <code>ld&nbsp;(XY+OFFSET),K</code> | 44353 | f(pc) | f(pc+1) | a(pc+2) | %:5 | w(EA) | |
| <code>ld&nbsp;(hl),BYTE</code> | 433 | | f(pc) | r(pc+1) | w(hl) | | |
| <code>ld&nbsp;(XY+OFFSET),BYTE</code> | 44353 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3):2 | w(EA) | |
| <code>ld&nbsp;a,(bc)</code> | 3 | | f(pc) | r(bc) | | | |
| <code>ld&nbsp;a,(de)</code> | 3 | | f(pc) | r(de) | | | |
| <code>ld&nbsp;a,(WORD)</code> | 4333 | | f(pc) | a(pc+1) | a(pc+2) | r(WORD) | |
| <code>ld&nbsp;(bc),a</code> | 43 | | f(pc) | w(bc) | | | |
| <code>ld&nbsp;(de),a</code> | 43 | | f(pc) | w(de) | | | |
| <code>ld&nbsp;(WORD),a</code> | 4333 | | f(pc) | a(pc+1) | a(pc+2) | w(WORD) | |
| <code>ld&nbsp;a,i</code> | 45 | f(pc) | f(pc):1 | | | | |
| <code>ld&nbsp;a,r</code> | 45 | f(pc) | f(pc):1 | | | | |
| <code>ld&nbsp;i,a</code> | 45 | f(pc) | f(pc):1 | | | | |
| <code>ld&nbsp;r,a</code> | 45 | f(pc) | f(pc):1 | | | | |
| <code>ld&nbsp;SS,WORD</code> | 433 | | f(pc) | a(pc+1) | a(pc+2) | | |
| <code>ld&nbsp;XY,WORD</code> | 4433 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3) | | |
| <code>ld&nbsp;hl,(WORD)</code> | 43333 | | f(pc) | a(pc+1) | a(pc+2) | r(WORD) | r(WORD+1) |
| <code>ld&nbsp;SS,(WORD)</code> | 443333 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3) | r(WORD) | r(WORD+1) |
| <code>ld&nbsp;XY,(WORD)</code> | 443333 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3) | r(WORD) | r(WORD+1) |
| <code>ld&nbsp;(WORD),hl</code> | 43333 | | f(pc) | a(pc+1) | a(pc+2) | w(WORD) | w(WORD+1) |
| <code>ld&nbsp;(WORD),SS</code> | 443333 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3) | w(WORD) | w(WORD+1) |
| <code>ld&nbsp;(WORD),XY</code> | 443333 | f(pc) | f(pc+1) | a(pc+2) | a(pc+3) | w(WORD) | w(WORD+1) |
| <code>ld&nbsp;sp,hl</code> | 6 | | f(pc):2 | | | | |
| <code>ld&nbsp;sp,XY</code> | 46 | f(pc) | f(pc+1):2 | | | | |
| <code>push&nbsp;TT</code> | 533 | | f(pc):1 | w(sp-1) | w(sp-2) | | |
| <code>push&nbsp;XY</code> | 4533 | f(pc) | f(pc+1):1 | w(sp-1) | w(sp-2) | | |
| <code>pop&nbsp;TT</code> | 433 | | f(pc) | r(sp) | r(sp+1) | | |
| <code>pop&nbsp;XY</code> | 4433 | f(pc) | f(pc+1) | r(sp) | r(sp+1) | | |
| <code>ex&nbsp;de,hl</code> | 4 | | f(pc) | | | | |
| <code>ex&nbsp;af,af'</code> | 4 | | f(pc) | | | | |
| <code>exx</code> | 4 | | f(pc) | | | | |
| <code>ex&nbsp;(sp),hl</code> | 43435 | | f(pc) | r(sp) | r(sp+1):1 | w(sp+1) | w(sp):2 |
| <code>ex&nbsp;(sp),XY</code> | 443435 | f(pc) | f(pc+1) | r(sp) | r(sp+1):1 | w(sp+1) | w(sp):2 |
| <code>ldX</code> | 4435 | f(pc) | f(pc+1) | r(hl) | w(de):2 | | |
| <code>ldXr</code> | 4435[5] | f(pc) | f(pc+1) | r(hl) | w(de):2 | [%:5] | |
| <code>cpX</code> | 4435 | f(pc) | f(pc+1) | r(hl) | %:5 | | |
| <code>cpXr</code> | 4435[5] | f(pc) | f(pc+1) | r(hl) | %:5 | [%:5] | |
| <code>U&nbsp;[a,]K</code> | 4 | | f(pc) | | | | |
| <code>U&nbsp;[a,]P</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>U&nbsp;[a,]BYTE</code> | 43 | | f(pc) | a(pc+1) | | | |
| <code>U&nbsp;\[a,\](hl)</code> | 43 | | f(pc) | r(hl) | | | |
| <code>U&nbsp;\[a,\](XY+OFFSET)</code> | 44353 | f(pc) | f(pc+1) | a(pc+2) | %:5 | r(EA) | |
| <code>V&nbsp;J</code> | 4 | | f(pc) | | | | |
| <code>V&nbsp;O</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>V&nbsp;(hl)</code> | 443 | | f(pc) | r(hl):1 | write(hl) | | |
| <code>V&nbsp;(XY+OFFSET)</code> | 443543 | f(pc) | f(pc+1) | a(pc+2) | %:5 | r(EA):1 | w(EA) |
| <code>daa</code> | 4 | | f(pc) | | | | |
| <code>cpl</code> | 4 | | f(pc) | | | | |
| <code>neg</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>ccf</code> | 4 | | f(pc) | | | | |
| <code>scf</code> | 4 | | f(pc) | | | | |
| <code>nop</code> | 4 | | f(pc) | | | | |
| <code>halt</code> | 4 | | f(pc) | | | | |
| <code>di</code> | 4 | | f(pc) | | | | |
| <code>ei</code> | 4 | | f(pc) | | | | |
| <code>im&nbsp;0</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>im&nbsp;1</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>im&nbsp;2</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>add&nbsp;hl,SS</code> | 443 | | f(pc) | %:4 | %:3 | | |
| <code>adc&nbsp;hl,SS</code> | 4443 | f(pc) | f(pc+1) | %:4 | %:3 | | |
| <code>sbc&nbsp;hl,SS</code> | 4443 | f(pc) | f(pc+1) | %:4 | %:3 | | |
| <code>add&nbsp;XY,WW</code> | 4443 | f(pc) | f(pc+1) | %:4 | %:3 | | |
| <code>inc&nbsp;SS</code> | 6 | | f(pc):2 | | | | |
| <code>inc&nbsp;XY</code> | 46 | f(pc) | f(pc+1):2 | | | | |
| <code>dec&nbsp;SS</code> | 6 | | f(pc):2 | | | | |
| <code>dec&nbsp;XY</code> | 46 | f(pc) | f(pc+1):2 | | | | |
| <code>rlca</code> | 4 | | f(pc) | | | | |
| <code>rla</code> | 4 | | f(pc) | | | | |
| <code>rrca</code> | 4 | | f(pc) | | | | |
| <code>rra</code> | 4 | | f(pc) | | | | |
| <code>G&nbsp;K</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>G&nbsp;(hl)</code> | 4443 | f(pc) | f(pc+1) | r(hl):1 | w(hl) | | |
| <code>rld</code> | 44343 | f(pc) | f(pc+1) | r(hl) | %:4 | w(hl) | |
| <code>rrd</code> | 44343 | f(pc) | f(pc+1) | r(hl) | %:4 | w(hl) | |
| <code>bit&nbsp;N,K` | 44 | f(pc) | f(pc+1) | | | | |
| <code>bit&nbsp;N,(hl)</code> | 444 | f(pc) | f(pc+1) | r(hl):1 | | | |
| <code>M&nbsp;N,K</code> | 44 | f(pc) | f(pc+1) | | | | |
| <code>M&nbsp;N,(hl)</code> | 4443 | f(pc) | f(pc+1) | r(hl):1 | w(hl) | | |
| <code>jp&nbsp;WORD</code> | 433 | | f(pc) | a(pc+1) | a(pc+2) | | |
| <code>jp&nbsp;Z,WORD</code> | 433 | | f(pc) | a(pc+1) | a(pc+2) | | |
| <code>jr&nbsp;OFFSET</code> | 435 | | f(pc) | a(pc+1) | %:5 | | |
| <code>jr&nbsp;Z,OFFSET</code> | 43[5] | | f(pc) | a(pc+1) | [%:5] | | |
| <code>jp&nbsp;(hl)</code> | 4 | | f(pc) | | | | |
| <code>jp&nbsp;(XY)</code> | 44 | | f(pc) | | | | |
| <code>djnz&nbsp;OFFSET</code> | 53[5] | | f(pc):1 | a(pc+1) | [%:5] | | |
| <code>call&nbsp;WORD</code> | 43433 | | f(pc) | a(pc+1) | a(pc+2):1 | w(sp-1) | w(sp-2) |
| <code>call&nbsp;Z,WORD</code> | 433/43433 | | f(pc) | a(pc+1) | a(pc+2)[:1] | [w(sp-1)] | [w(sp-2)] |
| <code>ret</code> | 433 | | f(pc) | r(sp) | r(sp+1) | | |
| <code>ret&nbsp;Z</code> | 5[33] | | f(pc):1 | [read(sp)] | [r(sp+1)] | | |
| <code>reti/retn</code> | 4433 | f(pc) | f(pc+1) | r(sp) | r(sp+1) | | |
| <code>rst&nbsp;N</code> | 533 | | f(pc):1 | w(sp-1) | w(sp-2) | | |
| <code>in&nbsp;a,(BYTE)</code> | 434 | | f(pc) | a(pc+1) | i((a<<8)\|BYTE) | | |
| <code>in&nbsp;J,(c)</code> | 444 | f(pc) | f(pc+1) | i(bc) | | | |
| <code>in&nbsp;(c)</code> | 444 | f(pc) | f(pc+1) | i(bc) | | | |
| <code>inX</code> | 4543 | f(pc) | f(pc+1):1 | i(bc) | w(hl) | | |
| <code>inXr</code> | 4543[5] | f(pc) | f(pc+1):1 | i(bc) | w(hl) | [%:5] | |
| <code>out&nbsp;(BYTE),a</code> | 434 | | f(pc) | a(pc+1) | o((a<<8)\|BYTE) | | |
| <code>out&nbsp;(c),J</code> | 444 | f(pc) | f(pc+1) | o(bc) | | | |
| <code>out&nbsp;(c),0</code> | 444 | f(pc) | f(pc+1) | o(bc) | | | |
| <code>outX</code> | 4534 | f(pc) | f(pc+1):1 | r(hl) | o(bc) | | |
| <code>otXr</code> | 4534[5] | f(pc) | f(pc+1):1 | r(hl) | o(bc) | [%:5] | |



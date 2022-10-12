| Assembly              | T-states       | prefix M1  | M1             | M2             | M3               | M4          | M5            |
| --------------------- | -------------- | ---------- | -------------- | -------------- | ---------------- | ----------- | --------------|
| `ld J,K`              |  4:4           |            | opcode(pc)     |                |                  |             |               |
| `ld O,P`              |  8:44          | prefix(pc) | opcode(pc+1)   |                |                  |             |               |
| `ld J,BYTE`           |  7:43          |            | opcode(pc)     | argument(pc+1) |                  |             |               |
| `ld O,BYTE`           | 11:443         | prefix(pc) | opcode(pc+1)   | argument(pc+2) |                  |             |               |
| `ld J,(hl`)           |  7:43          |            | opcode(pc)     | read(hl)       |                  |             |               |
| `ld J,(XY+OFFSET`)    | 19:44353       | prefix(pc) | opcode(pc+1)   | argument(pc+2) | %:5              | read(EA)    |               |
| `ld (hl),K`           |  7:43          |            | opcode(pc)     | write(hl)      |                  |             |               |
| `ld (XY+OFFSET),K`    | 19:44353       | prefix(pc) | opcode(pc+1)   | argument(pc+2) | %:5              | write(EA)   |               |
| `ld (hl),BYTE`        | 10:433         |            | opcode(pc)     | argument(pc+1) | write(hl)        |             |               |
| `ld (XY+OFFSET)+BYTE` | 19:44353       | prefix(pc) | opcode(pc+1)   | argument(pc+2) | argument(pc+3):2 | write(EA)   |               |
| `ld a,(bc`)           | 7:43           |            | opcode(pc)     | read(bc)       |                  |             |               |
| `ld a,(de`)           | 7:43           |            | opcode(pc)     | read(de)       |                  |             |               |
| `ld a,(WORD`)         | 13:4333        |            | opcode(pc)     | argument(pc+1) | argument(pc+2)   | read(WORD)  |               |
| `ld (bc,a`            |  7:43          |            | opcode(pc)     | write(bc)      |                  |             |               |
| `ld (de,a`            |  7:43          |            | opcode(pc)     | write(de)      |                  |             |               |
| `ld (WORD),a`         | 13:4333        |            | opcode(pc)     | argument(pc+1) | argument(pc+2)   | write(WORD) |               |
| `ld a,i`              |  9:45          | perfix(pc) | opcode(pc):1   |                |                  |             |               |
| `ld a,r`              |  9:45          | perfix(pc) | opcode(pc):1   |                |                  |             |               |
| `ld i,a`              |  9:45          | perfix(pc) | opcode(pc):1   |                |                  |             |               |
| `ld r,a`              |  9:45          | perfix(pc) | opcode(pc):1   |                |                  |             |               |
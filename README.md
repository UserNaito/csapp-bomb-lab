# รายงาน CS:APP Bomb Lab

หา input ที่ถูกต้องของแต่ละ phase โดยอ่าน assembly (x86-64) ของโปรแกรม `bomb` และใช้ GDB ตรวจสอบ เพื่อไม่ให้โปรแกรมเรียก `explode_bomb`

| Phase | รหัสที่พบ |
|---|---|
| 1 | `Border relations with Canada have never been better.` |
| 2 | `1 2 4 8 16 32` |
| 3 | `0 207` |
| 4 | `7 0` |
| 5 | `ionefg` |
| 6 | `4 3 2 1 6 5` |

## วิธีวิเคราะห์ที่ใช้กับทุก phase

1. หา `call explode_bomb` แล้วดู `cmp` หรือ `test` กับคำสั่งกระโดดที่อยู่ก่อนหน้า เพื่อรู้เงื่อนไขที่ต้องเป็นจริง
2. ไล่ย้อนว่าค่าที่ถูกเทียบมาจาก input ส่วนไหน และเทียบกับอะไร
3. หา input ที่ผ่านทุกเงื่อนไข
4. ใช้ GDB ดูค่าใน register และหน่วยความจำเพื่อยืนยัน แล้วรันทดสอบ

ทุกครั้งที่เปิด GDB จะตั้ง `break explode_bomb` ก่อน เพื่อให้หยุดก่อนระเบิดเมื่อคำตอบผิด

```
gdb ./bomb
(gdb) break explode_bomb
(gdb) run answers.txt
```

`answers.txt` เก็บคำตอบบรรทัดละ phase

---

## Phase 1

### 1. การวิเคราะห์ Assembly

```
400ee4: mov    $0x402400,%esi
400ee9: call   401338 <strings_not_equal>
400eee: test   %eax,%eax
400ef0: je     400ef7
400ef2: call   40143a <explode_bomb>
```

- `strings_not_equal` รับ argument 2 ตัว ตัวแรกใน `%rdi` คือ input ที่ `main` ส่งมา ตัวที่สองใน `%esi` คือ address `0x402400`
- `test %eax,%eax` ตรวจว่าค่าที่คืนมาเป็น 0 หรือไม่ ถ้าเป็น 0 `je` จะข้าม `explode_bomb`
- **เงื่อนไข:** `strings_not_equal` ต้องคืน 0 คือ input ต้องเหมือนข้อความที่ `0x402400` ทุกตัวอักษร

### 2. คำสั่ง GDB และผลลัพธ์

ดูข้อความที่โปรแกรมใช้เทียบ:

```
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

หยุดก่อนและหลังเรียก `strings_not_equal` เพื่อยืนยัน:

```
(gdb) break *0x400ee9
(gdb) break *0x400eee
(gdb) run answers.txt
(gdb) x/s $rdi
0x603780 <input_strings>:  "Border relations with Canada have never been better."
(gdb) x/s $rsi
0x402400:  "Border relations with Canada have never been better."
(gdb) continue
(gdb) p $eax
$1 = 0
```

`$rdi` คือข้อความที่ป้อน และ `$rsi` คือเฉลย ทั้งสองเหมือนกัน `%eax` จึงเป็น 0 ตรงกับที่วิเคราะห์ไว้

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `Border relations with Canada have never been better.`

**เหตุผล:** ตรงกับข้อความที่ `0x402400` ทุกตัว ทำให้ `%eax` เป็น 0 และ `je` กระโดดข้าม `explode_bomb`

**ผล:** `Phase 1 defused. How about the next one?`

---

## Phase 2

### 1. การวิเคราะห์ Assembly

```
400f02: mov    %rsp,%rsi
400f05: call   40145c <read_six_numbers>
400f0a: cmpl   $0x1,(%rsp)
400f0e: je     400f30
400f10: call   40143a <explode_bomb>
400f17: mov    -0x4(%rbx),%eax
400f1a: add    %eax,%eax
400f1c: cmp    %eax,(%rbx)
400f1e: je     400f25
400f20: call   40143a <explode_bomb>
400f25: add    $0x4,%rbx
400f29: cmp    %rbp,%rbx
400f2c: jne    400f17
400f30: lea    0x4(%rsp),%rbx
400f35: lea    0x18(%rsp),%rbp
400f3a: jmp    400f17
```

- `read_six_numbers` อ่านเลข 6 ตัวเก็บเรียงกันเริ่มที่ `(%rsp)` ตัวละ 4 bytes เหมือน array `a[0]` ถึง `a[5]`
- **เงื่อนไขที่ 1:** `cmpl $0x1,(%rsp)` บังคับให้ `a[0]` เป็น 1
- `jne 400f17` กระโดดย้อนกลับ แสดงว่าเป็น loop โดย `%rbx` เริ่มที่ `a[1]` และจบเมื่อถึง `%rbp` คือ `rsp + 24` หลังเลขตัวที่ 6
- `-0x4(%rbx)` คือเลขตัวก่อนหน้า และ `add %eax,%eax` คือคูณ 2
- **เงื่อนไขที่ 2:** `a[i]` ต้องเท่ากับ `a[i-1] * 2` ตั้งแต่ตัวที่ 2 ถึงตัวที่ 6

### 2. คำสั่ง GDB และผลลัพธ์

ดูเลขที่อ่านเข้ามา หลัง `read_six_numbers` ทำงานเสร็จ:

```
(gdb) break *0x400f0a
(gdb) break *0x400f1c
(gdb) run answers.txt
(gdb) x/6dw $rsp
0x7fffffff8fa0:  1   2   4   8
0x7fffffff8fb0:  16  32
```

ยืนยันว่าเลข 6 ตัวเก็บเรียงกันจาก `(%rsp)` จริง จากนั้นดูค่าที่ถูกเทียบใน loop:

```
(gdb) continue
(gdb) p $eax
$1 = 2
(gdb) x/dw $rbx
0x7fffffff8fa4:  2
(gdb) continue
(gdb) p $eax
$2 = 4
(gdb) x/dw $rbx
0x7fffffff8fa8:  4
```

`%eax` คือ 2 เท่าของตัวก่อนหน้า และเท่ากับเลขที่ `%rbx` ชี้ทุกรอบ ส่วน address ของ `%rbx` เพิ่มทีละ 4 ตรงกับการเลื่อนไปเลขตัวถัดไป

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `1 2 4 8 16 32`

**เหตุผล:** ตัวแรกเป็น 1 และทุกตัวเป็น 2 เท่าของตัวก่อนหน้า จึงผ่านทั้งสองเงื่อนไข มีคำตอบเดียวเพราะตัวแรกกำหนดตัวที่เหลือทั้งหมด

**ผล:** `That's number 2.  Keep going!`

---

## Phase 3

### 1. การวิเคราะห์ Assembly

```
400f47: lea    0xc(%rsp),%rcx
400f4c: lea    0x8(%rsp),%rdx
400f51: mov    $0x4025cf,%esi
400f5b: call   400bf0 <__isoc99_sscanf@plt>
400f60: cmp    $0x1,%eax
400f63: jg     400f6a
400f65: call   40143a <explode_bomb>
400f6a: cmpl   $0x7,0x8(%rsp)
400f6f: ja     400fad
400f71: mov    0x8(%rsp),%eax
400f75: jmp    *0x402470(,%rax,8)
400f7c: mov    $0xcf,%eax
400f81: jmp    400fbe
        ... (case อื่นรูปแบบเดียวกัน)
400fad: call   40143a <explode_bomb>
400fbe: cmp    0xc(%rsp),%eax
400fc2: je     400fc9
400fc4: call   40143a <explode_bomb>
```

- `sscanf` เก็บเลขตัวแรก `a` ที่ `0x8(%rsp)` และตัวที่สอง `b` ที่ `0xc(%rsp)`
- **เงื่อนไขที่ 1:** `sscanf` คืนจำนวนค่าที่อ่านได้ ต้องมากกว่า 1 คือใส่เลขครบ 2 ตัว
- **เงื่อนไขที่ 2:** `cmpl $0x7` กับ `ja` เทียบแบบ unsigned ดังนั้น `a` ต้องอยู่ในช่วง 0 ถึง 7 เลขติดลบก็ระเบิด
- `jmp *0x402470(,%rax,8)` อ่าน address จากตารางช่องที่ `a` แล้วกระโดดไป คือ `switch (a)`
- **เงื่อนไขที่ 3:** แต่ละ case ใส่ค่าคงที่ลง `%eax` แล้วเทียบกับ `b` ต้องเท่ากัน

### 2. คำสั่ง GDB และผลลัพธ์

ดูรูปแบบ input:

```
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
```

แสดงว่าต้องใส่เลขจำนวนเต็มฐาน 10 จำนวน 2 ตัว จากนั้นดูตารางของ `switch`:

```
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

แต่ละช่องคือปลายทางของ case 0 ถึง 7 ตามลำดับ case 0 ไปที่ `0x400f7c` จึงดูคำสั่งตรงนั้น และแปลงเลขเป็นฐาน 10:

```
(gdb) x/2i 0x400f7c
0x400f7c <phase_3+57>:  mov    $0xcf,%eax
0x400f81 <phase_3+62>:  jmp    0x400fbe <phase_3+123>
(gdb) p 0xcf
$1 = 207
```

ทำแบบเดียวกันกับทุก case ได้คำตอบที่เป็นไปได้ทั้งหมด:

| a | กระโดดไป | ค่าคงที่ | b |
|---|---|---|---|
| 0 | `0x400f7c` | `0xcf` | 207 |
| 1 | `0x400fb9` | `0x137` | 311 |
| 2 | `0x400f83` | `0x2c3` | 707 |
| 3 | `0x400f8a` | `0x100` | 256 |
| 4 | `0x400f91` | `0x185` | 389 |
| 5 | `0x400f98` | `0xce` | 206 |
| 6 | `0x400f9f` | `0x2aa` | 682 |
| 7 | `0x400fa6` | `0x147` | 327 |

ยืนยันค่าที่ถูกเทียบตอนรัน:

```
(gdb) break *0x400fbe
(gdb) run answers.txt
(gdb) p $eax
$2 = 207
(gdb) x/dw $rsp+0xc
0x7fffffff8fcc:  207
```

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `0 207` (เลือกจาก 8 ชุดที่ใช้ได้)

**เหตุผล:** ใส่ครบ 2 ตัว, `a = 0` อยู่ในช่วง 0 ถึง 7 และ `b = 207` ตรงกับค่าคงที่ของ case 0

**ผล:** `Halfway there!`

---

## Phase 4

### 1. การวิเคราะห์ Assembly

`phase_4`:

```
40101a: mov    $0x4025cf,%esi
401024: call   400bf0 <__isoc99_sscanf@plt>
401029: cmp    $0x2,%eax
40102c: jne    401035
40102e: cmpl   $0xe,0x8(%rsp)
401033: jbe    40103a
401035: call   40143a <explode_bomb>
40103a: mov    $0xe,%edx
40103f: mov    $0x0,%esi
401044: mov    0x8(%rsp),%edi
401048: call   400fce <func4>
40104d: test   %eax,%eax
40104f: jne    401058
401051: cmpl   $0x0,0xc(%rsp)
401056: je     40105d
401058: call   40143a <explode_bomb>
```

- เลขตัวแรก `a` อยู่ที่ `0x8(%rsp)` และตัวที่สอง `b` อยู่ที่ `0xc(%rsp)` เหมือน phase 3
- **เงื่อนไขที่ 1:** `sscanf` ต้องอ่านได้ 2 ตัว
- **เงื่อนไขที่ 2:** `a` ต้องไม่เกิน 14 (`jbe` เทียบแบบ unsigned เลขติดลบจึงไม่ผ่าน)
- **เงื่อนไขที่ 3:** `func4` ที่รับ `a`, 0 และ 14 ต้องคืน 0
- **เงื่อนไขที่ 4:** `b` ต้องเป็น 0

`func4`:

```
400fd2: mov    %edx,%eax
400fd4: sub    %esi,%eax
400fd6: mov    %eax,%ecx
400fd8: shr    $0x1f,%ecx
400fdb: add    %ecx,%eax
400fdd: sar    $1,%eax
400fdf: lea    (%rax,%rsi,1),%ecx
400fe2: cmp    %edi,%ecx
400fe4: jle    400ff2
400fe6: lea    -0x1(%rcx),%edx
400fe9: call   400fce <func4>
400fee: add    %eax,%eax
400ff0: jmp    401007
400ff2: mov    $0x0,%eax
400ff7: cmp    %edi,%ecx
400ff9: jge    401007
400ffb: lea    0x1(%rcx),%esi
400ffe: call   400fce <func4>
401003: lea    0x1(%rax,%rax,1),%eax
```

- `%esi` คือขอบล่าง `%edx` คือขอบบน และ `%ecx` คือตัวกลางของช่วง = ขอบล่าง + (ขอบบน - ขอบล่าง) / 2
- ฟังก์ชันเรียกตัวเองโดยลดช่วงลงครึ่งหนึ่ง จึงเป็น binary search แบบ recursion
  - ตัวกลางมากกว่า `a`: ค้นครึ่งซ้าย แล้วคืนผลลัพธ์ × 2
  - ตัวกลางน้อยกว่า `a`: ค้นครึ่งขวา แล้วคืนผลลัพธ์ × 2 + 1
  - ตัวกลางเท่ากับ `a`: คืน 0
- ถ้าเคยไปครึ่งขวา ผลลัพธ์จะไม่เป็น 0 ดังนั้น `a` ต้องเป็นเลขที่พบโดยไม่เคยไปทางขวา
- ตัวกลางเมื่อไปทางซ้ายอย่างเดียวคือ 7, 3, 1, 0 จึงเป็นค่า `a` ที่ใช้ได้ทั้งหมด

### 2. คำสั่ง GDB และผลลัพธ์

ดูค่าที่ส่งเข้า `func4`:

```
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
(gdb) break *0x401048
(gdb) break *0x400fe2
(gdb) break *0x40104d
(gdb) run answers.txt
(gdb) p $edi
$1 = 7
(gdb) p $esi
$2 = 0
(gdb) p $edx
$3 = 14
```

ยืนยันว่า `func4` รับ `a = 7` ขอบล่าง 0 และขอบบน 14 จากนั้นดูตัวกลางใน `func4` และค่าที่คืน:

```
(gdb) continue
(gdb) p $ecx
$4 = 7
(gdb) p $edi
$5 = 7
(gdb) continue
(gdb) p $eax
$6 = 0
```

ตัวกลางรอบแรกคือ 7 เท่ากับ `a` พอดี ฟังก์ชันจึงคืน 0 โดยไม่ต้องเรียกตัวเองต่อ

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `7 0` (ใช้ `0 0`, `1 0` หรือ `3 0` ได้เช่นกัน)

**เหตุผล:** ใส่ครบ 2 ตัว, 7 ไม่เกิน 14, `func4` คืน 0 เพราะ 7 เป็นตัวกลางของช่วงแรก และเลขตัวที่สองเป็น 0

**ผล:** `So you got that one.  Try this one.`

---

## Phase 5

### 1. การวิเคราะห์ Assembly

```
40107a: call   40131b <string_length>
40107f: cmp    $0x6,%eax
401082: je     4010d2
401084: call   40143a <explode_bomb>
40108b: movzbl (%rbx,%rax,1),%ecx
40108f: mov    %cl,(%rsp)
401092: mov    (%rsp),%rdx
401096: and    $0xf,%edx
401099: movzbl 0x4024b0(%rdx),%edx
4010a0: mov    %dl,0x10(%rsp,%rax,1)
4010a4: add    $0x1,%rax
4010a8: cmp    $0x6,%rax
4010ac: jne    40108b
4010ae: movb   $0x0,0x16(%rsp)
4010b3: mov    $0x40245e,%esi
4010b8: lea    0x10(%rsp),%rdi
4010bd: call   401338 <strings_not_equal>
4010c2: test   %eax,%eax
4010c4: je     4010d9
4010c6: call   40143a <explode_bomb>
```

- **เงื่อนไขที่ 1:** ข้อความต้องยาว 6 ตัวอักษรพอดี
- `jne 40108b` กระโดดย้อนกลับ จึงเป็น loop 6 รอบ โดย `%rbx` ชี้ input และ `%rax` เป็นลำดับตัวอักษร
- ในแต่ละรอบ `and $0xf,%edx` เก็บเฉพาะ 4 บิตท้ายของรหัส ASCII ได้เลข 0 ถึง 15 แล้วใช้เป็นลำดับไปหยิบตัวอักษรจากตารางที่ `0x4024b0`
- ตัวอักษรที่หยิบได้ถูกเก็บเรียงกันเป็นข้อความใหม่ที่ `0x10(%rsp)`
- **เงื่อนไขที่ 2:** ข้อความใหม่ต้องเหมือนข้อความที่ `0x40245e`

### 2. คำสั่ง GDB และผลลัพธ์

ดูข้อความเป้าหมายและตารางตัวอักษร:

```
(gdb) x/s 0x40245e
0x40245e:  "flyers"
(gdb) x/16c 0x4024b0
0x4024b0 <array.3449>:    109 'm'  97 'a'   100 'd'  117 'u'  105 'i'  101 'e'  114 'r'  115 's'
0x4024b8 <array.3449+8>:  110 'n'  102 'f'  111 'o'  116 't'  118 'v'  98 'b'   121 'y'  108 'l'
```

หาว่าตัวอักษรแต่ละตัวของ `flyers` อยู่ลำดับที่เท่าไรในตาราง (เริ่มนับจาก 0) แล้วเลือกตัวอักษรที่ 4 บิตท้ายของ ASCII ตรงกับลำดับนั้น:

| ต้องการ | ลำดับในตาราง | ฐาน 16 | ตัวอักษรที่เลือก | ASCII |
|---|---|---|---|---|
| f | 9 | `0x9` | i | `0x69` |
| l | 15 | `0xf` | o | `0x6f` |
| y | 14 | `0xe` | n | `0x6e` |
| e | 5 | `0x5` | e | `0x65` |
| r | 6 | `0x6` | f | `0x66` |
| s | 7 | `0x7` | g | `0x67` |

ยืนยันข้อความที่ถูกแปลงแล้วก่อนเทียบ:

```
(gdb) break *0x40107f
(gdb) break *0x4010bd
(gdb) run answers.txt
(gdb) p $eax
$1 = 6
(gdb) continue
(gdb) x/s $rbx
0x6038c0 <input_strings+320>:  "ionefg"
(gdb) x/s $rdi
0x7fffffff8fb0:  "flyers"
(gdb) x/s $rsi
0x40245e:  "flyers"
```

ความยาวเป็น 6 และ `ionefg` ถูกแปลงเป็น `flyers` ตรงกับข้อความเป้าหมาย

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `ionefg`

**เหตุผล:** ยาว 6 ตัวอักษร และเมื่อแปลงผ่านตารางได้ `flyers` มีคำตอบอื่นได้อีก เพราะตัวอักษรหลายตัวมี 4 บิตท้ายเหมือนกัน เช่น `i` (`0x69`) กับ `y` (`0x79`)

**ผล:** `Good work!  On to the next...`

---

## Phase 6

### 1. การวิเคราะห์ Assembly

ฟังก์ชันนี้ยาว จึงแบ่งเป็น 5 ส่วน

**ส่วนที่ 1: ตรวจเลข 6 ตัว** (`0x401106` ถึง `0x401151`)

```
401106: call   40145c <read_six_numbers>
401117: mov    0x0(%r13),%eax
40111b: sub    $0x1,%eax
40111e: cmp    $0x5,%eax
401121: jbe    401128
401123: call   40143a <explode_bomb>
        ...
401138: mov    (%rsp,%rax,4),%eax
40113b: cmp    %eax,0x0(%rbp)
40113e: jne    401145
401140: call   40143a <explode_bomb>
```

- **เงื่อนไขที่ 1:** เลขแต่ละตัวลบ 1 แล้วต้องไม่เกิน 5 คืออยู่ในช่วง 1 ถึง 6
- **เงื่อนไขที่ 2:** เป็น loop ซ้อน loop ที่เทียบเลขแต่ละตัวกับตัวที่อยู่ถัดไปทั้งหมด ห้ามซ้ำกัน
- สองเงื่อนไขรวมกันแปลว่า input ต้องเป็นเลข 1 ถึง 6 เรียงสลับกัน

**ส่วนที่ 2: แปลงเลข** (`0x401153` ถึง `0x40116d`)

```
40115b: mov    $0x7,%ecx
401160: mov    %ecx,%edx
401162: sub    (%rax),%edx
401164: mov    %edx,(%rax)
```

- เลขแต่ละตัว `x` ถูกแทนด้วย `7 - x`

**ส่วนที่ 3: หา node ตามเลข** (`0x40116f` ถึง `0x4011a9`)

```
401176: mov    0x8(%rdx),%rdx
4011a4: mov    $0x6032d0,%edx
401188: mov    %rdx,0x20(%rsp,%rsi,2)
```

- `mov 0x8(%rdx),%rdx` อ่าน address ถัดไปมาแทนตัวเอง เป็นลักษณะของ linked list ที่เริ่มที่ `0x6032d0`
- เลขที่แปลงแล้วบอกว่าต้องการ node ลำดับที่เท่าไร แล้วเก็บ address ของ node นั้นไว้ตั้งแต่ `0x20(%rsp)`

**ส่วนที่ 4: ต่อ linked list ใหม่** (`0x4011ab` ถึง `0x4011d9`)

- นำ node มาต่อกันใหม่ตามลำดับที่เก็บไว้ และให้ node สุดท้ายชี้ไปที่ 0

**ส่วนที่ 5: ตรวจการเรียง** (`0x4011da` ถึง `0x4011f5`)

```
4011df: mov    0x8(%rbx),%rax
4011e3: mov    (%rax),%eax
4011e5: cmp    %eax,(%rbx)
4011e7: jge    4011ee
4011e9: call   40143a <explode_bomb>
```

- **เงื่อนไขที่ 3:** ค่าของ node ปัจจุบันต้องมากกว่าหรือเท่ากับ node ถัดไปทุกคู่ คือต้องเรียงจากมากไปน้อย

### 2. คำสั่ง GDB และผลลัพธ์

ดูข้อมูลใน linked list:

```
(gdb) x/24wx 0x6032d0
0x6032d0 <node1>:  0x0000014c  0x00000001  0x006032e0  0x00000000
0x6032e0 <node2>:  0x000000a8  0x00000002  0x006032f0  0x00000000
0x6032f0 <node3>:  0x0000039c  0x00000003  0x00603300  0x00000000
0x603300 <node4>:  0x000002b3  0x00000004  0x00603310  0x00000000
0x603310 <node5>:  0x000001dd  0x00000005  0x00603320  0x00000000
0x603320 <node6>:  0x000001bb  0x00000006  0x00000000  0x00000000
```

แต่ละ node ประกอบด้วยค่า หมายเลข node และ address ของ node ถัดไป เมื่อเรียงค่าจากมากไปน้อยแล้วแปลงกลับด้วย `7 - x` จะได้ input:

| ลำดับ | Node | ค่า | input = 7 - หมายเลข node |
|---|---|---|---|
| 1 | 3 | `0x39c` = 924 | 4 |
| 2 | 4 | `0x2b3` = 691 | 3 |
| 3 | 5 | `0x1dd` = 477 | 2 |
| 4 | 6 | `0x1bb` = 443 | 1 |
| 5 | 1 | `0x14c` = 332 | 6 |
| 6 | 2 | `0x0a8` = 168 | 5 |

ยืนยันการแปลงเลข โดยหยุดก่อนและหลังส่วนที่ 2:

```
(gdb) break *0x40110b
(gdb) break *0x40116f
(gdb) break *0x4011da
(gdb) break *0x4011e5
(gdb) run answers.txt
(gdb) x/6dw $rsp
0x7fffffff8f50:  4  3  2  1
0x7fffffff8f60:  6  5
(gdb) continue
(gdb) x/6dw $rsp
0x7fffffff8f50:  3  4  5  6
0x7fffffff8f60:  1  2
```

เลขถูกแปลงเป็นลำดับ node ที่ต้องการ จากนั้นดูลำดับ address ของ node และค่าคู่แรกที่ถูกเทียบ:

```
(gdb) continue
(gdb) x/6gx $rsp+0x20
0x7fffffff8f70:  0x00000000006032f0  0x0000000000603300
0x7fffffff8f80:  0x0000000000603310  0x0000000000603320
0x7fffffff8f90:  0x00000000006032d0  0x00000000006032e0
(gdb) continue
(gdb) p *(int*)$rbx
$1 = 924
(gdb) p $eax
$2 = 691
```

node เรียงเป็น 3, 4, 5, 6, 1, 2 และ 924 มากกว่า 691 จึงผ่านคู่แรก คู่ที่เหลือเป็นไปตามตาราง

### 3. รหัสที่พบ เหตุผล และผลการทดสอบ

**รหัส:** `4 3 2 1 6 5`

**เหตุผล:** เป็นเลข 1 ถึง 6 ไม่ซ้ำกัน และเมื่อแปลงด้วย `7 - x` จะต่อ node เป็น 3, 4, 5, 6, 1, 2 ซึ่งมีค่าเรียงจากมากไปน้อย มีคำตอบเดียวเพราะค่าของทุก node ไม่ซ้ำกัน

**ผล:** `Congratulations! You've defused the bomb!`

---

## ผลการทดสอบรวม

```
$ ./bomb answers.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```

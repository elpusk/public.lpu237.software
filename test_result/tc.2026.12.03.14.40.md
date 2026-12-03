# lpu230 installer 1.8.76 PKG SW test

* [x] PASS
* [ ] FAIL

## sample conditions

* the used SW package
  * lpu230_1_8_76.msi
  * lpu230_x64_1_8_76.msi
  * lpu230_msr_only_1_8_76.msi


* the tested device
  * [x] lpu237-C type ganymede
  * [x] lpu237-F00NU type elara

* the tested Firmware version.
  * lpu23x_00038.rom = callisto-v3.25, ganymede-v5.25.0.0, europa-v1.3.0.0, himalia-v2.7.0.0, elara-v1.4.0.0 


## test case

1. <u>OPOS MSR</u>

  * [x] c type 장비만 인식.
  * [x] 인식된 장비 카드 읽기 성공.

2. <u>tg_lpu237_dll.dll 사용하는 application</u>

  * [x] c type 장비만 인식.
  * [x] 인식된 장비 카드 읽기 성공.

3. <u>OPOS Keylock</u>

  * [x] f type 장비만 인식.
  * [x] 인식된 ibutton 읽기 성공.

4. <u>tg_lpu237_ibutton.dll 사용하는 application</u>

  * [x] f type 장비만 인식.
  * [x] 인식된 ibutton 읽기 성공.

# 2018/12/16
* when using cx_oracle and insert into table, get Oracle 901 error(char is greater than 128). The reason is that OS is english language and did not setup **NLS_LANG**. 
```bash
set NLS_LANG=UTF-8
```
* when using pandas to write hdf file, in the 4th file, get hdf error, some thing "block3 error". Actually, it is because of disk is out of space.

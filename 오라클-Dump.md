### 1. 첨부파일

[BACKUP_SPRING_PROJECT.DMP](https://github.com/SiSt-ProjectTeam/CultureCenter/files/13772850/BACKUP_SPRING_PROJECT.DMP)

[backup_spring_project.log](https://github.com/SiSt-ProjectTeam/CultureCenter/files/13772851/backup_spring_project.log)


### 2. 백업 관련 명령어
~~~
-- export dump 명령어
expdp mvcpro/mvc1team directory=DATA_PUMP_DIR dumpfile=backup_spring_project.dmp logfile=backup_spring_project.log schemas=mvcpro

-- import dump 명령어
impdp mvcpro/mvc1team directory=DATA_PUMP_DIR dumpfile=backup_yuheejin_7043.dmp logfile=backup_yuheejin_7043.log schemas=mvcpro
~~~
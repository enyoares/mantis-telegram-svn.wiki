Welcome to the mantis-telegram-svn wiki!

#telegram
https://core.telegram.org/bots/samples
https://core.telegram.org/bots


##php
* https://core.telegram.org/bots/samples/hellobot
* https://irazasyed.github.io/telegram-bot-sdk/api/v2.0.0/Telegram/Bot/Commands.html
* https://github.com/irazasyed/telegram-bot-sdk
1. mantis/bug_update.php
2. config_inc.php
3. custom_function_api.php
4. checkincurl.php



#mantis

#svn

#APM
http://www.apmsetup.com/apmuse.php

#reference
* http://www.mantisbt.org/bugs/view.php?id=8847
* http://egloos.zum.com/winchild/v/9265586
* http://egloos.zum.com/magenta/v/1454578
* http://isulnara.com/wp/archives/246

#curl

* > @rem set DETAILS_FILE=svnfile_85869
* > @rem set LOG_FILE=svnfile_85869_Log
* > @rem echo p_JonghoonPark >> DETAILS_FILE%
* > @rem echo issue #000001  [프로그램][파티레이드UI][124]  >>  %DETAILS_FILE%
* > @rem echo - 파티레이드 죽음과 동시에 게임 끝날때, 잠시 나타나는 부활 패널 누르면 진행불가되는 현상수정.  >> %DETAILS_FILE%
* > @rem echo - 파티레이드 부활 버튼 중복 터치 방지 코드 추가.  >> %DETAILS_FILE%
* > @rem echo SVN Revision:85869    >> %DETAILS_FILE%
* > @rem C:\APM_Setup\Server\PHP5\php.exe C:\APM_Setup\htdocs\scripts\checkin.php <%DETAILS_FILE% >%LOG_FILE%
* > curl -d "user=administrator&log=fixed #2 이건 내가 아는데 그냥 리소스 문제임... " http://localhost/scripts/checkincurl.php
* > @rem curl -d "user=administrator&log=issue #2 한글 테스트" http://localhost/scripts/checkincurl.php

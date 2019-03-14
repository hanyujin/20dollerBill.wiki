[보안설정]  
`$ vi /etc/ssh/sshd_config  `  
데몬 25000 포트 변경  
`$ vi /etc/sysconfig/iptables `   
방화벽 25000 포트 변경  
`$ service sshd restart  `  
`$ service iptables restart  `  
PermitRootLogin no 설정  

[Simple command]  
`$ mkdir -p ./test3/test2/test1`  
파일 모두 생성  
`$ cp -R ./teswt3  `  
하위폴더까지 모두 복사  
`$ rm -rf 디렉토리명  `  
디렉토리 삭제  
`$ mv ./file ./dir/ `     
파일을 dir 폴더 명으로 이동시켜줌  
`$ mv ./dir ./yujin`  
dir에서 yujin 으로 명칭 바꿔줌   
`$ df- h`    
마운트된 리스트보여줌  

[vim]  
`$ yum install vum `    
`$ vim dir`  
이동해서 경로이동가능    

[vi 사용법]  
**o** 한줄 띄우고 inset  
**v** 키 이동하면서 스크롤 됨    
**y** 복사  
**p** 붙여넣기  
**:set number** 소스에 줄넘버 붙여짐  
**2yy** 2줄 복사  
**p** 붙여넣기   
**r** 한개만 리플레이스  
**:?찾을문자** 문자열 찾기  
**n** 다음  
**shift+n**  
**dd** 한줄삭제  
**3dd** 세줄삭제  
**:u** 한개 취소  
**ctrl + r** 되돌리기 

[user]  
`$ useradd testyujin`  
`$ ll /home`  
`$ passwd testyujin`  
`$ su testyujin`  
`$ su `  
`$ cd /home/testyujin`  
`$ chmod 600 .test`  
`$ chown testyujin. test`    
`$ chowon root.testyujin test`  


## 프로세스  
* Storage (SSD, HDD)  
가격이 저렴  
저장하고 읽는 속도가 느림  
용량이 큼  
프로그램이 깔려있음
* Memory (RAM)  
가격이 비쌈  
실행 할 프로그램을 적재 시킴     
* Processor (CPU)   
프로세스를 처리하는 애  
사용자가 입력하는 command 

## 프로세스 모니터링  
* ps명령어  
`$ps `  
`$ps aux`  
`$ps aux | grep apache`  
아파치를 포함한 프로세스만 출력  
`$sudo kill 프로세스 PID`  
PID: 프로세스 ID  
`$sudo top`  
`$sudo htop`  
MEM - 물리적인 메모리의 크기   
RES - 실제적인 메모리의 사용량    
Load average - 프로세스의 점유율   
1분, 5분, 15분간의 cpu 점유율   
f10 종료 , f1도움말, f4 검색
부모 프로세스와 자식 프로세스의 관계를 보려면 `ps -ef`가  
프로세스 상태를 보는 용도로는 `ps aux`가 더 적당하다  

## 파일의 위치를 찾는 방법  
* 데이터를 보관하기 위한 용도  
* 명령을 보관하고 있는 실행 파일  
`$locate 파일명 `  
`locate *.log`  
`$man locate  `  
 locate는 database(mlocate)를 뒤진다. 디렉토리를 뒤지지 않음.  
`$sudo updatedb`  
 mlocate에 접근할 수 있음  
정보는 컴퓨터 안에 저장되어있는 파일들에 대한 정보  
빠르게 가져옴.  

* $find
디렉토리를 뒤짐, 성능은 떨어짐, 현재 상태를 가져옴.  
`$find --help | head  `  
`$find / -name *.log  `  
`$find ~ -name *.log `    
`$find . -type -name test.php`  
`$find . -type f -name "test.php" -exec rm -f {} \;  `  
`find /usr -type f ! -name '*.txt'`  
`find /usr -type f ! -empty`  
!: non-empty directories   
.:현재 디렉토리에서 삭제  
type: 확장자  (f:files, d:directories, l:symbolic links)
f: 파일인것  
-f: 묻지말고 삭제  
{}: 검색된 파일이 여기 위치  
 ~: 홈 디렉토리에서 찾겠다. 

* whereis        
`$whereis ls`   
`$echo $PATH`         
  기본적으로 PATH 가지고 있고, OS 는 PATH 변수에 담겨있는 디렉토리를 검사해서
  ls 파일이 존재하는지 차례대로 뒤진다. '환경변수'

## 백그라운드 실행  
`nano `  
`ctrl+z`   
 프로그램이 종료된 것 같지만 종료되지 않음.    
`$fg  `  
`$ls `    
`$jobs`   
 백그라운드에 존재하는 프로그램 확인    
`$vim`  
ctrl+z vim이 백그라운드로 감.  
`$jobs`  
[1]  Stopped nano  
[2]- Stopped vim  
[3]+ Stopped nano  
숫자 뒤 +는 $fg 실행 시 바로 실행되는 프로그램  
숫자 뒤 -는 그 다음 실행되는 프로그램  
숫자 선택 후 이동하고 싶으면` $fg %2` 로 입력하면됨  

`$jobs`    
[1]  Stopped nano    
[3]- Stopped nano    
[4]+ Stopped vim    

`$kill %4`    
`$kill -9 %4`  

모든 디렉토리를 보여줌  
`$ls -R / `  
`$ls -R / >result.txt 2> error.log`  
`$ls -alR / >result.txt 2> error.log & `  
$ jobs  
[4] Running $ls -alR / >result.txt 2> error.log &   
enter  
[4] Exit 1 $ls -alR / >result.txt 2> error.log &   
&: 실행이 끝났음을 알려줌

## Daemon   
항상 켜져있다.  
$ls, $mkdir, $rm -> not daemon   
`$sudo service apache2 start`  
`$sudo service apache2 stop`   
`$ps aux | grep apache2  `  


`$cd /etc/rc3.d`  
`$ls -l`  
S로 시작하는건 컴퓨터가 부팅 시 자동으로 daemon이 띄워져야 할 때  
K로 시작하는건 컴퓨터가 종료 시 자동으로 실행  
뒤에 01,02 는 우선순위  
_이름으로 link를걸어야함_  



## cron  
정기적으로 작업 처리   
`$ crontab -e `  
*/1 * * * * date >> date.log 2>$
일 분 단위로 시간을 출력해 줌     
2>$ 에러가 발생하면 표준 출력으로 redirection date.log에 같이 출력됨.  

`$ tail -f date.log`  

crontab (cron table) : cron 의 설정파일  
`$ps -ef | grep crond  `  
: 크론의 실행확인  
 
cron은 시작할 때 모든 곳에 설정파일들을 읽어 메모리에 저장해두고 휴지 상태에 들어간다.  
매 분마다 활성화 된 crontab 파일들이 있는지 확인하고 변경된 경우 설정을 다시 읽어 저장한다.  
실행할 작업이 있으면 실행시키고 다시 휴지 상태로 들어간다.  
_/var/spool/cron_
시스템 개별 사용자를 위한 crontab 파일 위치  
일반적으로 root 계정용 사용자당 1개 파일을 가짐   
_/etc/crontab_  
관리자가 직접 지정한 작업들을 설정, 임의의 사용자 권한으로 실행할 수 있다.  
시스템 관련 작업들을 등록해 사용하는 곳이다.  
_/etc/cron.d_
소프트웨어 패키지를 설치할 때 필요한 주기적인 작업을 등록하는 공간으로 사용한다.  
임의의 사용자 권한으로 실행할 수 있다.  

[crontab 파일 형식]   

필  드    의  미    범  위  
첫번째    분        0-59  
두번째    시        0-23  
세번째    일        0-31  
네번째    월        1-12  
다섯번째  요일      0-7 (0 또는 7=일요일, 1=월, 2=화,...)  
여섯번째  사용자명  /etc/crontab, /etc/cron.d 에 저장될 경우 필요  
일곱번째  작업명령  실행할 명령을 한줄로 쓴다.  

## 쉘  
$ alias l='ls -al'  
$ echo $SHELL  
$ nano .bashrc  
파일에 bash 실행 시 명령이나 작업을 실행시켜줌.  
[alias 등록]  
`$alias cc="clear"`  
`$unalias cc `  

## 다중 사용자 소개  
`$ id`     
uid(userid), gid(groupid)   
`$ who `   
이 시스템에 누가 접속했는지 보여줌.  
`$ ssh -p 3022 kkk@localhost `   

## 관리자와 일반 사용자  
$ su -root    
$ sudo passwd -u root   
$ sudo passwd -l root  
$ su -root  
  
* 사용자 추가
$ useradd -m newuser  
$ cd /home  
$ ls  
$ sudo passwd newuser  
$ su -newuser  
$ exit  
$ sudo usermod -a -G sudo newuser  
$ su -newuser  
$ sudo pwd   
newuser도 sudo 명령을 쓸 수 있게 함.  

* 권한
_  rw- rw- r-- 1 egoing egoing  0 Dec 4 23:19  perm.txt_  
첫번째: 타입   
두번째: access mode ( owner, group, other )   
[권한추가/삭제]  
`$ chomod o-r perm.txt`    
모든 사람들에게 read 권한을 뺌    
`$ chomod o+r perm.txt`  
권한을 추가함  

[실행의 개념과 권한설정]  
`$ nano hi-machine.sh`    
#!/bin/bash  
echo ihihihihi  
`$ ./hi-machine.sh `      
permission denied    
`$ /bin/bash hi-machine.sh`        
ihihihihi    
`$ chomod u+x hi-machine.sh`  
`$ ./hi-machine.sh`    
ihihihihi    

[directory의 권한]  
`$ chmod o+r perm`  
`$ chmod o-r perm`  
`$ chmod -R o+w perm`   
디렉토리 내에 있는 모든 디렉토리의 옵션을 변경  

`$ chmod 111 perm.txt`  
--x--x--x  
`$ chmod 110 perm.txt`  
--x--x---  
`$ chmod 777 perm.txt`  
rwxrwxrwx  
  
`$ chomod (ugoa)+-=(wrx)  `  
u(user)g(group)o(other)a(all) +,-,=w (write)r(read)x(excute)  

* 그룹 
$ useradd -G {group-name} username     
사용자를 추가하면서 그룹에 추가한다.    
$ groupadd groupname  
$ sudo !!  
직전에 입력했던 명령어를 쓴다.  
$ nano /etc/group  
그룹확인한다.  
$ usermod -a -G groupname anothername  
groupname에 anothername 사용자를 추가한다.  
$ chown root:groupname .  

## 인터넷,네트워크 그리고 서버
ip 주소 알아내기  
1. `$ ip addr `  
2. http://ipinfo.io/ip 접속  
3. `$ curl ipinfo.io/ip`  

curl 명령어는 public ip 출력   
ip addr private ip 출력  

## ssh
원격으로 쉘을 제어할 수 있는 방법   
client -----> server  
SSH Client   SSH server  

`$ sudo api-get purge openssh-server openssh-client`  
purge: 환경파일까지 모두 삭제됨  
`$ sudo api-get install openssh-server openssh-client`  
`$ sudo service ssh start`  
`$ sudo ps aux | grep ssh `  

`$ ip addr`  
client에서 실행   
`$ ssh hanyujin@xxx.xxx.x.xx`  
`$ exit`  
`$ ssh -p 22 hanyujin@xxx.xxx.x.xx`  

`$ ssh nano /etc/ssh/sshd_config`  
port 22-> port 2222  (ssh 의 포트 설정을 바꿈)  
`$ sudo service ssh restart`  

`$ ssh -p 2222 hanyujin@xxx.xxx.x.xx`    
client 에서 접속  

### 포트 포워딩  
`$ ip addr`  
`$ ifconfig`  
`$ ip route `  
default via xxx.xxx.x.x   
관리자 페이지> 포트포워드 설정   
내부 ip 주소 변경 , 규칙이름, 외부포트(default route port),내부포트  

`$ curl http://ipinfo.io/ip`  

## 도메인  
google.com(IPA)--> dns(domain name system)server --> 216.58.197.174  

## hosts file   
`$ elinks google.com`  
`$ elinks http://localhost`  
`$ nano /etc/hosts `  
파일을 열고 127.0.0.1 google.com 추가   
`$ elinks google.com`  
로컬 웹서버가 뜸  
hosts 파일을 먼저 검사하고 없으면 DNS서버에 접속해서 ip address을 알아냄  

## DNA  
`$ cat /etc/resolv.conf`      
nameserver 168.126.63.1     
nameserver 168.126.63.2   
도메인 구입  
`$ host egoing.ga`    
`$ dig +trace egoing.ga`      
  
## rsync  
`$ rsync -a src dest`  
dest 폴더에 src가 동기화됨.  
`$ rsync -a src/ dest`  
dest 폴더에 src폴더 안에 있는 파일이 모두 동기화됨.  

## 디렉토리 구조
1. / – Root  
Every single file and directory starts from the root directory.  
Only root user has write privilege under this directory.  
Please note that /root is root user’s home directory, which is not same as /.    

2. /bin – User Binaries  
Contains binary executables.  
Common linux commands you need to use in single-user modes are located under this directory.  
Commands used by all the users of the system are located here.  
For example: ps, ls, ping, grep, cp.  

3. /sbin – System Binaries  
Just like /bin, /sbin also contains binary executables.  
But, the linux commands located under this directory are used typically by system aministrator, for system maintenance purpose.  
For example: iptables, reboot, fdisk, ifconfig, swapon  

4. /etc – Configuration Files  
Contains configuration files required by all programs.  
This also contains startup and shutdown shell scripts used to start/stop individual programs.   
For example: /etc/resolv.conf, /etc/logrotate.conf  

5. /dev – Device Files  
Contains device files.  
These include terminal devices, usb, or any device attached to the system.  
For example: /dev/tty1, /dev/usbmon0  

6. /proc – Process Information  
Contains information about system process.  
This is a pseudo filesystem contains information about running process. 
For example: /proc/{pid} directory contains information about the process with that particular pid.  
This is a virtual filesystem with text information about system resources. For example: /proc/uptime  

7. /var – Variable Files  
var stands for variable files.  
Content of the files that are expected to grow can be found under this directory.  
This includes — system log files (/var/log); packages and database files (/var/lib); emails (/var/mail); print queues (/var/spool); lock files (/var/lock); temp files needed across reboots (/var/tmp);  

8. /tmp – Temporary Files  
컴퓨터를 껐다 키면 사라지는 데이터  
Directory that contains temporary files created by system and users.  
Files under this directory are deleted when system is rebooted.  

9. /usr – User Programs  
Contains binaries, libraries, documentation, and source-code for second level programs.  
/usr/bin contains binary files for user programs. 
If you can’t find a user binary under /bin, look under /usr/bin. For example: at, awk, cc, less, scp
/usr/sbin contains binary files for system administrators. 
If you can’t find a system binary under /sbin, look under /usr/sbin. 
For example: atd, cron, sshd, useradd, userdel
/usr/lib contains libraries for /usr/bin and /usr/sbin
/usr/local contains users programs that you install from source. 
For example, when you install apache from source, it goes under /usr/local/apache2

10. /home – Home Directories     
Home directories for all users to store their personal files.  
For example: /home/john, /home/nikita, /home/yujin
`$ cd ~ `  
사용자 루트로 바로 이동해줌  

11. /boot – Boot Loader Files  
Contains boot loader related files.  
Kernel initrd, vmlinux, grub files are located under /boot  
For example: initrd.img-2.6.32-24-generic, vmlinuz-2.6.32-24-generic  

12. /lib – System Libraries  
Contains library files that supports the binaries located under /bin and /sbin  
Library filenames are either ld* or lib*.so.*  
For example: ld-2.11.1.so, libncurses.so.5.7  

13. /opt – Optional add-on Applications  
opt stands for optional.  
Contains add-on applications from individual vendors.  
add-on applications should be **installed **under either /opt/ or /opt/ sub-directory.

14. /mnt – Mount Directory  
Temporary mount directory where sysadmins can mount filesystems.  

15. /media – Removable Media Devices  
Temporary mount directory for removable devices.  
For examples, /media/cdrom for CD-ROM; /media/floppy for floppy drives;  
 /media/cdrecorder for CD writer  

16. /srv – Service Data  
srv stands for service.  
Contains server specific services related data.  
For example, /srv/cvs contains CVS related data.  



Welcome to the study_linuxs wiki!
10_01_Linuxs‐주요 명령어
Sanghun Oh edited this page on May 30 · [2 revisions](https://github.com/yojulab/learn_computer_systems/wiki/10_01_Linuxs%E2%80%90%EC%A3%BC%EC%9A%94-%EB%AA%85%EB%A0%B9%EC%96%B4/_history)
1. ls: 디렉터리의 파일과 폴더 목록을 출력합니다.
# 현재 디렉터리의 파일과 폴더 목록 보기
ls

# 모든 파일(숨김 파일 포함)과 자세한 정보(권한, 소유자, 크기 등) 보기
ls -la
2. pwd: 현재 경로 확인
pwd
현재 작업 중인 디렉토리의 절대 경로를 확인.
cd: 현재 작업 디렉터리를 변경합니다.
# 홈 디렉터리로 이동
cd ~

# 상위 디렉터리로 이동
cd ..

# 특정 디렉터리로 이동
cd /usr/local/bin
4. mkdir: 디렉토리 생성
mkdir new_directory
새로운 디렉토리를 생성하려면 mkdir 명령어를 사용.
5. cat: 파일 내용 출력
cat file.txt
파일의 내용을 출력하려면 cat 명령어를 사용.
6. cp: 파일 복사
cp file.txt /path/to/destination
파일을 다른 위치로 복사하려면 cp 명령어를 사용.
cp -r dir/ /path/to/destination
디렉토리를 복사하려면 -r 옵션을 사용.
7. mv: 파일 이동 또는 이름 변경
mv file.txt /path/to/destination
파일을 이동하려면 mv 명령어를 사용.
mv old_name.txt new_name.txt
파일의 이름을 변경하려면 mv 명령어를 사용.
시스템 관리 명령어
sudo: 관리자 권한으로 명령을 실행합니다.
# 관리자 권한으로 패키지 설치
sudo apt install git

# 시스템 파일 수정 (관리자 권한이 필요)
sudo nano /etc/hosts
apt: 패키지 설치, 업데이트, 삭제 등 패키지 관리를 수행합니다.
# 패키지 목록 업데이트
sudo apt update

# 패키지 설치
sudo apt install vim

# 패키지 삭제
sudo apt remove vim
Pages 6
참고 자료
[Bash Manual](https://www.gnu.org/software/bash/manual/)
[Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
Clone this wiki locally
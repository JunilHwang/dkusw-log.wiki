## window에 docker 설치하기
https://www.bsidesoft.com/?p=7851#1-%25ec%259c%2588%25eb%258f%2584%25ec%259a%25b0%25ec%2597%2590-%25eb%258f%2584%25ec%25bb%25a4-%25ec%2584%25a4%25ec%25b9%2598%25ed%2595%2598%25ea%25b8%25b0

## window에 docker 설치시 오류 처리
### 명령어 실행
관리자 권한이 필요하다.
> bcdedit /set hypervisorlaunchtype off
### BIOS 설정
https://localbyflywheel.com/community/t/windows-help-im-getting-a-bios-error-about-vt-x-amd-v-during-installation/426

## docker로 mysql image 설정
https://blog.hanumoka.net/2018/04/29/docker-20180429-docker-install-mysql/

## docker에서 login 오류가 발생할 때
> Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
다음과 같은 오류가 발생한다는 것은, 로그인 상태가 아니라는 것.
따라서 로그인 명령을 수행하면 됨.
> docker login

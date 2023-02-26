# 개인 Repo fork 하는 방법

일단 github에서는 자기 자신의 repo를 fork하는 기능을 제공하지 않음(fork 메뉴가 disable 되어 있음)

그래서 아래와 같은 방법으로 하면 된다

git clone https://github.com/userName/Repo New_Repo

cd New_Repo

git remote set-url origin https://github.com/userName/New_Repo

git remote add upstream https://github.com/userName/Repo

git push origin master

git push --all

<출처 : https://stackoverflow.com/questions/10963878/how-do-you-fork-your-own-repository-on-github>


# 무료 이미지 다운로드
- https://pixabay.com/

- https://www.freepik.com/

- https://www.flaticon.com/


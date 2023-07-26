
### 협업 프로세스 🤝 
#### 로컬 저장소를 처음 설정할 경우(git bash 예시)
1. 원격 저장소와 동일한 이름(이 repo의 경우 Cockpybara)의 디렉터리를 편한 위치에 생성한다.
2. 해당 디렉터리로 이동후, `git init` 명령어를 통하여 해당 디렉터리를 git 저장소로 설정한다.
3. `git remote add <remote repo name> <remote repo url>` 명령을 통하여 remote repo를 설정한다. repo 별칭은 origin을 권장한다.

  _remote 직접 설정하고 아래 과정을 거칠 필요 없이 remote 설정과 repo 내용 복사를 동시에 실행하고 싶다면 `git clone <repo url>` 명령을 사용_

4. `git branch main`->`git checkout main` 혹은 `git checkout -b main` 명령을 통해 메인 브랜치를 생성하고 이동한다.
5. 원격 저장소와 로컬 저장소가 잘 연결되었는지 확인하고 싶다면 아무런 새로운 파일을 하나 추가하고 
   - `git add <filename>`
   - `git commit -m <commit message>` 혹은 `git commit` -> 커밋 메시지 작성(vim 임에 주의)
   아래 과정을 거쳐 새로운 커밋을 하나 생성한다.
6. 이후 해당 커밋을 원격에 반영하기 위해 `git push origin main` 을 실행한다.

_위는 정석적인 과정을 적어논 것으로, 실제 작업흐름은 아래를 참고하자_

### Workflow 🧑‍💼 
#### 우리가 채택한 브랜치 전략
브랜치 전략이란 버전관리를 좀 더 체계적으로 진행하고, 여러 개발자가 하나의 원격 저장소를 사용할때 저장소를 효과적으로 활용하기 위한 방법이다.
보편적으로 많이 사용되는 브랜치 전략에는 Git-flow와 Github-flow가 있다. (자세한 내용은 아래 문헌들 참고)
우리가 채택한 브랜치 전략은 명확히 어느 하나는 아니며, 상기 두 전략을 적절히 섞은 방식이라고 생각하면 편하다.
- `main` : 이 브랜치에는 개발과 테스트가 전부 완료된, 즉 배포 가능한 코드만이 누적된다.
- `develop` : 이 브랜치에는 개발 과정에서 일단 완성되었다고 판단되는 코드와 시행착오를 거친 모든 코드들이 누적된다.

이외 브랜치들은 `feature/#<issue number>` 의 형식으로 통일하여 생성, 통합되며 작업을 진행하며 해당 이슈(기능)과 관련된 
상세한 작업내역은 명확하고 일관성 있게 커밋을 통해 작성할 수 있게 구성하였다.(이것이 커밋 템플릿 도입의 이유이다.)
'상시 배포에 적합하고 단순한 Github-flow를 그냥 채택하지 왜 굳이 develop 브랜치를 두냐' 라고 생각할 수 있는데, 
이 프로젝트가 첫 프로젝트인 구성원들이 많고 개발 내역을 일괄적으로 확인할 수 있는 브랜치를 하나 두면 좀 더 개발 흐름을
 명확히 정리하기 좋다고 생각하여 develop 브랜치를 도입하였다.

#### Workflow
<img width="1200" alt="image" src="https://github.com/Minjae-An/Cockpybara/assets/101340860/2e0527cf-bde2-4749-96b6-c804b83f7745">

#### 참고 문헌
- 브랜치 전략 : https://blog.hwahae.co.kr/all/tech/9507
- 커밋 단위 : https://velog.io/@suker80/Git-Commit-%EB%8B%A8%EC%9C%84%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%AA%BC%EA%B0%9C%EB%8A%94%EA%B2%8C-%EC%A2%8B%EC%9D%84%EA%B9%8C



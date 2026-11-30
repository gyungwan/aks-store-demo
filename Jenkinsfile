// aks-store-demo CI (Jenkins VM). fork 저장소 루트에 둔다.
//   GitHub polling → 이미지 3개 빌드 → ACR push → deploy/demo 태그 커밋 → Argo CD가 배포
//   AKS에는 접근하지 않는다 (CD는 Argo CD, D13)
//
// Jenkins 잡 설정 (platform/jenkins/README.md)
//   - Pipeline script from SCM, Script Path: Jenkinsfile
//   - Poll SCM: H/3 * * * *, Included Regions: src/.*   ← 태그 커밋으로 무한 빌드되지 않게
//   - Credentials: github-deploy-key (SSH Username with private key, 쓰기 권한 deploy key)

pipeline {
  agent any

  options {
    disableConcurrentBuilds() // 두 빌드가 동시에 태그 커밋하지 않게
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    ACR_NAME   = 'acrdemohubgwlee'                    // 30-shared output acr_login_server 앞부분
    REGISTRY   = 'acrdemohubgwlee.azurecr.io'
    GIT_PUSH   = 'git@github.com:gyungwan/aks-store-demo.git'
    SERVICES   = 'order-service product-service store-front'
  }

  stages {
    stage('준비') {
      steps {
        script {
          // 이미지 태그 = 빌드한 커밋 SHA (어떤 코드로 만든 이미지인지 추적)
          env.IMAGE_TAG = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
        }
        sh '''
          # VM에 붙은 Managed Identity(id-demo-jenkins)로 로그인. 비밀번호·키 없음
          az login --identity --allow-no-subscriptions --output none
          az acr login --name "$ACR_NAME"
        '''
      }
    }

    stage('빌드·푸시') {
      steps {
        script {
          def builds = [:]
          for (s in env.SERVICES.split(' ')) {
            def svc = s // 클로저가 반복 변수를 잡지 않게 복사
            builds[svc] = {
              sh "docker build -t ${env.REGISTRY}/aks-store-demo/${svc}:${env.IMAGE_TAG} src/${svc}"
              sh "docker push ${env.REGISTRY}/aks-store-demo/${svc}:${env.IMAGE_TAG}"
            }
          }
          parallel builds
        }
      }
    }

    stage('매니페스트 태그 변경') {
      steps {
        dir('deploy/demo') {
          sh '''
            for svc in $SERVICES; do
              kustomize edit set image \
                "ghcr.io/azure-samples/aks-store-demo/${svc}=${REGISTRY}/aks-store-demo/${svc}:${IMAGE_TAG}"
            done
            cat kustomization.yaml
          '''
        }
      }
    }

    stage('커밋·푸시') {
      steps {
        // deploy key(저장소 1개 범위)로만 push. 개인 PAT를 쓰지 않는다
        sshagent(credentials: ['github-deploy-key']) {
          sh '''
            git config user.name  "jenkins-demo"
            git config user.email "jenkins-demo@users.noreply.github.com"
            git add deploy/demo/kustomization.yaml
            SHORT=$(echo "$IMAGE_TAG" | cut -c1-7)
            git commit -m "deploy(demo): aks-store ${SHORT} [skip ci]" || { echo "변경 없음"; exit 0; }
            # Jenkins는 커밋을 detached HEAD로 체크아웃한다 → HEAD를 main으로 push
            # 그사이 main이 앞서 나갔으면 거부된다(rejected). 다음 polling 빌드가 다시 처리한다
            git push "$GIT_PUSH" HEAD:main
          '''
        }
      }
    }
  }

  post {
    always {
      // 빌드마다 쌓이는 이미지 정리 (OS 디스크 64GB)
      sh 'docker image prune -af --filter "until=72h" || true'
    }
  }
}

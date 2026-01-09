# 3단계

### 1. CD 도입 배경 및 목적

- CI 이후 단계에서 CD가 필요한 이유
    - CI는 코드 변경 사항을 자동으로 빌드, 테스트하여 코드 품질과 안정성을 검증하는 단계에 집중한다.
    - 그러나 CI만으로는 검증된 산출물이 실제 운영 환경에 반영되는 과정까지 보장하지 못하며, 이로 인해 배포 단계가 수동 작업으로 남는 한계가 존재한다.
    - 이러한 구조에서는 배포 시점마다 환경 설정 차이, 작업 순서 누락 등이 발생할 수 있으며, 이는 서비스 장애로 이어질 가능성을 높인다.
    - 따라서 CI 이후 단계에서 검증된 결과물을 일관된 방식으로 배포하기 위한 CD 단계가 필수적이다.
- 배포 자동화를 통해 해결하고자 하는 문제
    - 배포 자동화의 주요 목적은 반복적이고 오류가 발생하기 쉬운 수동 배포 과정을 제거하는 데 있다.
    - 기존 수동 배포 방식은 배포 시간 편차가 크고, 담당자에 따라 절차가 달라질 수 있으며, 긴급 상황에서 빠른 대응이 어렵다는 문제를 가진다.
    - CD를 도입함으로써 배포 절차를 코드와 파이프라인으로 정의할 수 있고, 배포 성공 여부를 명확한 기준으로 판단할 수 있다.
    - 또한 배포 실패 시 즉각적인 롤백이나 대응이 가능해져, 배포 리스크를 사전에 통제 가능한 수준으로 관리할 수 있다.

---

### 2. CD 적용 범위 및 배포 전략 결정

- CD 적용 환경 범위
    - CD 적용 범위는 staging 및 운영(프로덕션) 환경까지로 설정한다.
    - 개발 과정에서 생성된 변경 사항은 dev 브랜치로 병합 시 staging 환경에 자동 배포되며, 이를 통해 운영 환경과 유사한 조건에서 통합 검증을 수행한다.
    - CI 단계에서 코드 빌드와 테스트를 통해 기능 단위의 안정성은 이미 검증되었다고 판단하며, 해당 산출물이 동일한 절차를 통해 staging 환경까지 자동으로 전달되도록 구성하였다.
    - 검증이 완료된 변경 사항은 main 브랜치로 병합되어 운영 환경 배포 후보가 되며, 수동 승인 이후 배포가 진행된다.
- 환경별 CD 전략 선택 (Delivery vs Deployment)
    
    
    | 구분 | Staging 환경 | Production 환경 |
    | --- | --- | --- |
    | 연결 브랜치 | dev | main |
    | CD 전략 | Continuous Deployment | Continuous Delivery |
    | 배포 트리거 | dev 브랜치로 PR 병합 시 | main 브랜치로 PR 병합 후 |
    | 배포 방식 | 자동 배포 | 승인 후 수동 트리거 배포 |
    | 목적 | 변경 사항의 빠른 통합 검증 | 운영 안정성 확보 및 배포 통제 |
    | 장애 영향 범위 | 내부 검증 환경 (사용자 영향 없음) | 실제 사용자에게 직접 영향 |
    | 설계 의도 | 빠른 피드백과 테스트 효율성 | 책임 있는 배포와 리스크 관리 |
    - 환경의 특성에 따라 서로 다른 CD 전략을 적용한다.
    - Staging 환경은 실제 사용자 영향이 없는 검증 환경이므로, dev 브랜치 병합 시 자동 배포를 통해 변경 사항을 빠르게 확인한다.
    - 반면 운영 환경은 안정성이 중요하기 때문에, main 브랜치 병합 후 승인 단계를 거쳐 배포가 이루어지도록 설계하였다.

---

### 3. 브랜치 / 트리거 전략

- CD 파이프라인은 운영 안정성과 배포 통제력 확보를 목표로, 브랜치 기반 트리거와 태그 기반 릴리즈를 병행하는 전략으로 설계하였다.
- **CD 트리거 기준**
    - **`dev` 브랜치 (자동 배포 대상)**
        - `dev` 브랜치는 기능 개발 결과가 통합되는 검증용 브랜치로 사용한다.
        - `dev` 브랜치에 Pull Request 병합이 발생하면 CI 파이프라인이 실행되며, 빌드 및 테스트를 통과한 산출물은 자동으로 배포된다.
        - 이를 통해 개발·검증 환경에서는 코드 변경 사항을 빠르게 확인하고, 기능 단위의 피드백 사이클을 단축한다.
    - **`main` 브랜치 (수동 승인 배포 대상)**
        - `main` 브랜치는 운영 환경에 반영될 최종 안정 코드만 관리하는 브랜치로 사용한다.
        - `main` 브랜치로의 병합 시에도 CI 파이프라인을 통해 빌드 및 테스트를 수행하여 배포 가능한 산출물을 생성한다.
        - 다만, `main` 브랜치 병합만으로 즉시 배포를 수행하지 않고, 관리자의 수동 승인 이후에만 CD가 실행되도록 하여 운영 배포 시점에 대한 통제와 안정성을 확보한다.
    - **태그 기반 릴리즈**
        - 운영 배포는 `v1.0.0`과 같은 버전 태그가 생성될 때만 CD 파이프라인이 트리거되도록 설계하였다.
        - 이를 통해 배포 가능한 시점을 명시적으로 선언하고, 실제 운영에 반영된 코드 버전을 명확히 추적할 수 있다.
        - 태그 단위로 배포 이력이 관리되므로, 장애 발생 시 이전 태그 기준으로 빠른 롤백이 가능하다.
- **승인 여부(수동 승인 단계)**
    - 운영 환경 배포 전에는 수동 승인 단계를 포함한 Continuous Delivery 방식을 채택한다.
    - 이를 통해 자동화의 효율성을 유지하면서도, 운영 배포에 대한 최종 통제권을 확보하여 장애 전파 위험을 최소화한다.

---

### 4. CD 파이프라인 전체 구조

- 브랜치의 역할에 따라 서로 다른 배포 흐름을 적용한다.
- `dev` 브랜치는 개발 결과를 검증하기 위한 기준 브랜치로 사용하며,
- `main` 브랜치는 실제 운영 환경 배포를 위한 기준 브랜치로 사용한다.

1. dev 브랜치 병합 시 배포 흐름 (개발 단계 검증)

| 단계 | 단계명 | 주요 내용 | 목적 / 결과 |
| --- | --- | --- | --- |
| 1 | PR 병합 | CI를 통과한 PR이 dev 브랜치에 병합 | 검증된 코드만 통합 |
| 2 | CI 아티팩트 활용 | CI에서 생성된 빌드 결과물 사용 | 빌드 시간 절약 |
| 3 | 자동 배포 실행 | CI 완료 후 자동으로 dev 서버에 배포 | 즉시 배포 환경 반영 |
| 4 | 배포 스크립트 실행 | 기존 프로세스 종료 → 새 버전 시작 → 헬스체크 | 배포 성공 여부 확인 |
| 5 | Discord 알림 | 배포 성공/실패 알림 발송 | 팀원 즉시 확인 가능 |
- 병합된 커밋을 기준으로 CI에서 검증된 빌드 산출물을 활용하여 배포 안정성을 확보한다.
- 검증된 CI 산출물은 별도의 승인 절차 없이 자동으로 dev 서버에 배포되며, 배포 즉시 개발 환경에 반영된다.
- 배포 스크립트는 기존 프로세스를 종료하고 새 버전을 시작한 후 헬스체크를 수행하여 배포 성공을 확인한다.

1. main 브랜치 병합 시 자동 배포 흐름 (운영 환경)

| 단계 | 단계명 | 주요 내용 | 목적 / 결과 |
| --- | --- | --- | --- |
| 1 | PR 병합 | CI를 통과한 PR이 main 브랜치에 병합 | 배포 대상 확정 |
| 2 | 수동 승인 대기 | GitHub Environment의 Required reviewers가 승인 | 배포 시점 통제 |
| 3 | CI 아티팩트 활용 | 승인 후 CI에서 생성된 빌드 결과물 사용 | 검증된 빌드 사용 |
| 4 | 백업 생성 | 현재 운영 중인 버전을 백업 디렉토리에 저장 | 롤백 준비 |
| 5 | 배포 실행 | 기존 프로세스 종료 → 새 버전 시작 → 헬스체크 | 새 버전 적용 |
| 6 | 배포 실패 시 롤백 | 헬스체크 실패 시 백업 버전으로 자동 복구 | 서비스 안정성 보장 |
| 7 | Discord 알림 | 배포 성공/실패 알림 발송 | 팀원 즉시 확인 가능  |
- PR 병합 후 배포 담당자의 수동 승인을 통해 배포 시점을 통제한다.
- 배포 전 현재 버전을 자동으로 백업하여 문제 발생 시 즉시 롤백할 수 있다.
- 배포 후 헬스체크를 통해 정상 동작을 확인하며, 실패 시 자동으로 이전 버전으로 롤백된다.

### 5. CD 파이프라인 구성 명세

- Frontend
    
    ```yaml
    # .github/workflows/frontend-cd.yml
    name: Frontend CD
    
    on:
      workflow_run:
        workflows: ["Frontend CI"]
        types:
          - completed
        branches:
          - dev
          - main
    
    env:
      APP_DIR: /home/ubuntu/app/frontend
      BUILD_DIR: /var/www/html
    
    jobs:
      deploy-dev:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'dev'
        runs-on: ubuntu-latest
        environment: development
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: frontend-build-dev-${{ github.event.workflow_run.head_sha }}
              path: ./build
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Display downloaded files
            run: |
              echo "Downloaded artifact contents:"
              ls -la ./build
          
          - name: Deploy to Dev Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              source: "build/*"
              target: "/tmp/frontend-deploy-dev"
              strip_components: 1
          
          - name: Move files and reload Nginx
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              script: |
                sudo rm -rf ${{ env.BUILD_DIR }}/dev/*
                sudo mkdir -p ${{ env.BUILD_DIR }}/dev
                sudo mv /tmp/frontend-deploy-dev/* ${{ env.BUILD_DIR }}/dev/
                sudo chown -R www-data:www-data ${{ env.BUILD_DIR }}/dev
                
                sudo nginx -t && sudo systemctl reload nginx
                
                sleep 2
                curl -f http://localhost/dev || exit 1
                echo "✅ Dev frontend deployed successfully"
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "Frontend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ Frontend Dev 배포 성공' || '❌ Frontend Dev 배포 실패' }}"
              embed-description: |
                **브랜치:** `dev`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
              embed-color: ${{ success() && '3066993' || '15158332' }}
    
      deploy-prod:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'main'
        runs-on: ubuntu-latest
        environment: 
          name: production
          url: https://your-domain.com
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: frontend-build-main-${{ github.event.workflow_run.head_sha }}
              path: ./build
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Display downloaded files
            run: |
              echo "Downloaded artifact contents:"
              ls -la ./build
          
          - name: Deploy build files to server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              source: "build/*"
              target: "/tmp/frontend-deploy"
              strip_components: 1
          
          - name: Execute deploy script
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                ./deploy.sh
          
          - name: Rollback on Failure
            if: failure()
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                ./rollback.sh
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "Frontend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ Frontend Production 배포 성공' || '❌ Frontend Production 배포 실패 (롤백 완료)' }}"
              embed-description: |
                **브랜치:** `main`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                ${{ failure() && '⚠️ 배포 실패로 자동 롤백되었습니다.' || '' }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
                [🌐 서비스 확인](https://your-domain.com)
              embed-color: ${{ success() && '3066993' || '15158332' }}
    ```
    
    ```yaml
    # /home/ubuntu/app/frontend/deploy.sh
    #!/bin/bash
    
    BUILD_DIR=/var/www/html
    TEMP_DIR=/tmp/frontend-deploy
    
    echo "Deploying frontend..."
    
    # 타임스탬프로 새 디렉토리 생성
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    NEW_DIR=${BUILD_DIR}_${TIMESTAMP}
    
    sudo mkdir -p $NEW_DIR
    sudo mv $TEMP_DIR/* $NEW_DIR/
    sudo chown -R www-data:www-data $NEW_DIR
    
    # 심볼릭 링크 업데이트
    sudo ln -sfn $NEW_DIR ${BUILD_DIR}_new
    sudo mv -Tf ${BUILD_DIR}_new $BUILD_DIR
    
    # Nginx 리로드
    sudo nginx -t && sudo systemctl reload nginx
    
    # 헬스체크
    sleep 2
    if curl -f http://localhost; then
        echo "✅ Deployment successful"
        # 오래된 디렉토리 정리 (최근 3개만 유지)
        ls -dt ${BUILD_DIR}_* 2>/dev/null | tail -n +4 | xargs -r sudo rm -rf
        exit 0
    else
        echo "❌ Deployment failed"
        exit 1
    fi
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/frontend/deploy.sh
    
    ```
    
    ```yaml
    # /home/ubuntu/app/frontend/rollback.sh
    #!/bin/bash
    
    BUILD_DIR=/var/www/html
    BACKUP_DIR=/home/ubuntu/backups/frontend
    
    echo "Rolling back..."
    LATEST_BACKUP=$(ls -t $BACKUP_DIR/backup_*.tar.gz | head -1)
    
    if [ -z "$LATEST_BACKUP" ]; then
        echo "❌ No backup found"
        exit 1
    fi
    
    # 복원용 디렉토리 생성
    RESTORE_DIR=${BUILD_DIR}_restore_$(date +%Y%m%d_%H%M%S)
    sudo mkdir -p $RESTORE_DIR
    sudo tar -xzf $LATEST_BACKUP -C $RESTORE_DIR
    sudo chown -R www-data:www-data $RESTORE_DIR
    
    # 심볼릭 링크 업데이트
    sudo ln -sfn $RESTORE_DIR ${BUILD_DIR}_new
    sudo mv -Tf ${BUILD_DIR}_new $BUILD_DIR
    
    sudo systemctl reload nginx
    echo "✅ Rollback successful"
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/frontend/rollback.sh
    ```
    
- Backend
    
    ```yaml
    # .github/workflows/backend-cd.yml
    name: Backend CD
    
    on:
      workflow_run:
        workflows: ["Backend CI"]
        types:
          - completed
        branches:
          - dev
          - main
    
    env:
      APP_DIR: /home/ubuntu/app/backend
    
    jobs:
      deploy-dev:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'dev'
        runs-on: ubuntu-latest
        environment: development
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: backend-jar-dev-${{ github.event.workflow_run.head_sha }}
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Display downloaded files
            run: |
              echo "Downloaded artifact contents:"
              ls -la
          
          - name: Deploy JAR to Dev Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              source: "*.jar"
              target: "/tmp/backend-deploy"
          
          - name: Deploy to Dev Server
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                
                # JAR 파일 이동
                mv /tmp/backend-deploy/*.jar ./app.jar
                
                # 배포 스크립트 실행
                ./deploy.sh
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "Backend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ Backend Dev 배포 성공' || '❌ Backend Dev 배포 실패' }}"
              embed-description: |
                **브랜치:** `dev`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
              embed-color: ${{ success() && '3066993' || '15158332' }}
    
      deploy-prod:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'main'
        runs-on: ubuntu-latest
        environment: 
          name: production
          url: https://your-domain.com
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: backend-jar-main-${{ github.event.workflow_run.head_sha }}
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Display downloaded files
            run: |
              echo "Downloaded artifact contents:"
              ls -la
          
          - name: Create Backup on Production Server
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                BACKUP_DIR=/home/ubuntu/backups/backend
                TIMESTAMP=$(date +%Y%m%d_%H%M%S)
                mkdir -p $BACKUP_DIR
                
                # 현재 JAR 파일 백업
                if [ -f "${{ env.APP_DIR }}/app.jar" ]; then
                  cp ${{ env.APP_DIR }}/app.jar $BACKUP_DIR/app_$TIMESTAMP.jar
                  echo "✅ JAR backup created: app_$TIMESTAMP.jar"
                fi
                
                # 오래된 백업 삭제 (최근 5개만 유지)
                ls -t $BACKUP_DIR/app_*.jar 2>/dev/null | tail -n +6 | xargs -r rm
                
                echo "Backup completed"
          
          - name: Deploy JAR to Production Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              source: "*.jar"
              target: "/tmp/backend-deploy"
          
          - name: Deploy to Production Server
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                
                # JAR 파일 이동
                mv /tmp/backend-deploy/*.jar ./app.jar
                
                # 배포 스크립트 실행
                ./deploy.sh
          
          - name: Rollback on Failure
            if: failure()
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                ./rollback.sh
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "Backend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ Backend Production 배포 성공' || '❌ Backend Production 배포 실패 (롤백 완료)' }}"
              embed-description: |
                **브랜치:** `main`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                ${{ failure() && '⚠️ 배포 실패로 자동 롤백되었습니다.' || '' }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
                [🌐 서비스 확인](https://your-domain.com)
              embed-color: ${{ success() && '3066993' || '15158332' }}
    ```
    
    ```yaml
    # /home/ubuntu/app/backend/deploy.sh
    #!/bin/bash
    
    APP_DIR=/home/ubuntu/app/backend
    PORT=8080
    
    cd $APP_DIR
    
    echo "Stopping existing process..."
    PID=$(lsof -ti:$PORT)
    if [ ! -z "$PID" ]; then
        kill -15 $PID
        sleep 5
    fi
    
    echo "Starting application..."
    nohup java -jar app.jar > logs/application.log 2>&1 &
    
    echo "Waiting for startup..."
    sleep 10
    
    # 헬스체크
    if curl -f http://localhost:$PORT/actuator/health || curl -f http://localhost:$PORT/health; then
        echo "✅ Deployment successful"
        exit 0
    else
        echo "❌ Deployment failed"
        exit 1
    fi
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/backend/deploy.sh
    ```
    
    ```yaml
    # /home/ubuntu/app/backend/rollback.sh
    #!/bin/bash
    
    APP_DIR=/home/ubuntu/app/backend
    BACKUP_DIR=/home/ubuntu/backups/backend
    
    cd $APP_DIR
    
    echo "Rolling back..."
    LATEST_JAR=$(ls -t $BACKUP_DIR/app_*.jar | head -1)
    
    if [ -z "$LATEST_JAR" ]; then
        echo "❌ No backup found"
        exit 1
    fi
    
    cp $LATEST_JAR ./app.jar
    ./deploy.sh
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/backend/rollback.sh
    ```
    
- AI
    
    ```yaml
    # .github/workflows/ai-cd.yml
    name: AI CD
    
    on:
      workflow_run:
        workflows: ["AI CI"]
        types:
          - completed
        branches:
          - dev
          - main
    
    env:
      APP_DIR: /home/ubuntu/app/ai-backend
    
    jobs:
      deploy-dev:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'dev'
        runs-on: ubuntu-latest
        environment: development
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: ai-backend-dev-${{ github.event.workflow_run.head_sha }}
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Deploy to Dev Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              source: "ai-backend.tar.gz"
              target: "/tmp/ai-backend-deploy"
          
          - name: Run deployment
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.DEV_SERVER_HOST }}
              username: ${{ secrets.DEV_SERVER_USER }}
              key: ${{ secrets.DEV_SERVER_SSH_KEY }}
              envs: DEV_DATABASE_URL,DEV_API_KEY,DEV_OPENAI_API_KEY
              script: |
                cd ${{ env.APP_DIR }}
                
                # 현재 코드 삭제 (venv, logs 제외)
                find . -maxdepth 1 ! -name 'venv' ! -name 'logs' ! -name 'deploy.sh' ! -name 'rollback.sh' ! -name '.' ! -name '..' -exec rm -rf {} +
                
                # 새 코드 압축 해제
                tar -xzf /tmp/ai-backend-deploy/ai-backend.tar.gz
                
                # 환경 변수를 인자로 전달하여 배포 스크립트 실행
                ENVIRONMENT=development \
                DATABASE_URL="${{ secrets.DEV_DATABASE_URL }}" \
                API_KEY="${{ secrets.DEV_API_KEY }}" \
                OPENAI_API_KEY="${{ secrets.DEV_OPENAI_API_KEY }}" \
                ./deploy.sh
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "AI Backend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ AI Backend Dev 배포 성공' || '❌ AI Backend Dev 배포 실패' }}"
              embed-description: |
                **브랜치:** `dev`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
              embed-color: ${{ success() && '3066993' || '15158332' }}
    
      deploy-prod:
        if: |
          github.event.workflow_run.conclusion == 'success' && 
          github.event.workflow_run.head_branch == 'main'
        runs-on: ubuntu-latest
        environment: 
          name: production
          url: https://your-domain.com
        
        steps:
          - name: Download artifact
            uses: actions/download-artifact@v4
            with:
              name: ai-backend-main-${{ github.event.workflow_run.head_sha }}
              github-token: ${{ secrets.GITHUB_TOKEN }}
              run-id: ${{ github.event.workflow_run.id }}
          
          - name: Create Backup
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                BACKUP_DIR=/home/ubuntu/backups/ai-backend
                TIMESTAMP=$(date +%Y%m%d_%H%M%S)
                mkdir -p $BACKUP_DIR
                
                cd ${{ env.APP_DIR }}
                
                # 현재 코드 백업 (venv, logs 제외)
                tar -czf $BACKUP_DIR/ai-backend_$TIMESTAMP.tar.gz \
                  --exclude='venv' \
                  --exclude='logs' \
                  --exclude='__pycache__' \
                  --exclude='*.pyc' \
                  .
                
                echo "✅ Backup created"
                
                # 오래된 백업 삭제 (최근 5개만 유지)
                ls -t $BACKUP_DIR/ai-backend_*.tar.gz 2>/dev/null | tail -n +6 | xargs -r rm
          
          - name: Deploy to Production Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              source: "ai-backend.tar.gz"
              target: "/tmp/ai-backend-deploy"
          
          - name: Run deployment
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                
                # 현재 코드 삭제 (venv, logs, 스크립트 제외)
                find . -maxdepth 1 ! -name 'venv' ! -name 'logs' ! -name 'deploy.sh' ! -name 'rollback.sh' ! -name '.' ! -name '..' -exec rm -rf {} +
                
                # 새 코드 압축 해제
                tar -xzf /tmp/ai-backend-deploy/ai-backend.tar.gz
                
                # 환경 변수를 인자로 전달하여 배포 스크립트 실행
                ENVIRONMENT=production \
                DATABASE_URL="${{ secrets.PROD_DATABASE_URL }}" \
                API_KEY="${{ secrets.PROD_API_KEY }}" \
                OPENAI_API_KEY="${{ secrets.PROD_OPENAI_API_KEY }}" \
                ./deploy.sh
          
          - name: Rollback on Failure
            if: failure()
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                cd ${{ env.APP_DIR }}
                
                # 환경 변수를 전달하여 롤백 실행
                ENVIRONMENT=production \
                DATABASE_URL="${{ secrets.PROD_DATABASE_URL }}" \
                API_KEY="${{ secrets.PROD_API_KEY }}" \
                OPENAI_API_KEY="${{ secrets.PROD_OPENAI_API_KEY }}" \
                ./rollback.sh
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "AI Backend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ AI Backend Production 배포 성공' || '❌ AI Backend Production 배포 실패 (롤백 완료)' }}"
              embed-description: |
                **브랜치:** `main`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                ${{ failure() && '⚠️ 배포 실패로 자동 롤백되었습니다.' || '' }}
                
                [📋 CD 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
                [🌐 서비스 확인](https://your-domain.com)
              embed-color: ${{ success() && '3066993' || '15158332' }}
    ```
    
    ```yaml
    #!/bin/bash
    
    APP_DIR=/home/ubuntu/app/ai-backend
    PORT=8000
    
    cd $APP_DIR
    
    echo "Stopping existing process..."
    PID=$(lsof -ti:$PORT)
    if [ ! -z "$PID" ]; then
        kill -15 $PID
        sleep 5
    fi
    
    echo "Activating virtual environment..."
    source venv/bin/activate
    
    echo "Installing dependencies..."
    pip install -r requirements.txt
    
    echo "Starting application with environment variables..."
    # 환경 변수를 export하여 애플리케이션에서 사용 가능하도록 함
    export ENVIRONMENT="$ENVIRONMENT"
    export DATABASE_URL="$DATABASE_URL"
    export API_KEY="$API_KEY"
    export OPENAI_API_KEY="$OPENAI_API_KEY"
    
    nohup uvicorn main:app --host 0.0.0.0 --port $PORT > logs/application.log 2>&1 &
    
    echo "Waiting for startup..."
    sleep 10
    
    # 헬스체크
    if curl -f http://localhost:$PORT/health || curl -f http://localhost:$PORT/docs; then
        echo "✅ Deployment successful"
        exit 0
    else
        echo "❌ Deployment failed"
        exit 1
    fi
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/ai-backend/deploy.sh
    ```
    
    ```yaml
    #!/bin/bash
    
    APP_DIR=/home/ubuntu/app/ai-backend
    BACKUP_DIR=/home/ubuntu/backups/ai-backend
    
    cd $APP_DIR
    
    echo "Rolling back..."
    LATEST_BACKUP=$(ls -t $BACKUP_DIR/ai-backend_*.tar.gz | head -1)
    
    if [ -z "$LATEST_BACKUP" ]; then
        echo "❌ No backup found"
        exit 1
    fi
    
    # 현재 코드 삭제 (venv 제외)
    find . -maxdepth 1 ! -name 'venv' ! -name 'logs' ! -name '.' ! -name '..' -exec rm -rf {} +
    
    # 백업 복원
    tar -xzf $LATEST_BACKUP
    
    # 환경 변수는 이미 전달되어 있으므로 deploy.sh 실행
    ./deploy.sh
    ```
    
    ```yaml
    chmod +x /home/ubuntu/app/ai-backend/rollback.sh
    ```
    

- 시크릿 관리 방식
    - GitHub Actions Secrets 및 Environment Secrets를 활용하여 배포 과정에서 필요한 민감 정보를 안전하게 관리한다.
    - 모든 시크릿은 소스 코드 및 워크플로우 파일에 직접 노출되지 않도록 분리하여 관리하며, 환경별로 접근 범위와 사용 목적을 명확히 구분하였다.
    - 환경별 시크릿 분리
        - Staging과 Production 환경은 서로 다른 시크릿을 사용하여 접근 권한 혼용 및 운영 환경 오배포를 방지한다.
            
            ```yaml
            공통:
            - DISCORD_WEBHOOK_URL
            
            CI용:
            - DB_URL, DB_USERNAME, DB_PASSWORD, DB_NAME (Backend CI)
            - REACT_APP_API_URL (Frontend CI, 선택)
            
            CD용 (Dev):
            - DEV_SERVER_HOST
            - DEV_SERVER_USER
            - DEV_SERVER_SSH_KEY
            - DEV_DB_URL, DEV_DB_USERNAME, DEV_DB_PASSWORD (Backend)
            - DEV_DATABASE_URL, DEV_API_KEY, DEV_OPENAI_API_KEY (AI Backend)
            
            CD용 (Prod):
            - PROD_SERVER_HOST
            - PROD_SERVER_USER
            - PROD_SERVER_SSH_KEY
            - PROD_DB_URL, PROD_DB_USERNAME, PROD_DB_PASSWORD (Backend)
            - PROD_DATABASE_URL, PROD_API_KEY, PROD_OPENAI_API_KEY (AI Backend)
            ```
            

### **5.1 배포 준비 단계**

배포 준비 단계는 CI 파이프라인이 완료된 후 CD 파이프라인이 시작되기 전에 수행되는 사전 검증 및 설정 과정입니다.

**1) CI 파이프라인 완료 확인**

- CD 워크플로우는 `workflow_run` 이벤트를 통해 트리거되며, CI 워크플로우의 성공 여부를 확인합니다.
- `github.event.workflow_run.conclusion == 'success'` 조건을 통해 CI가 **정상 완료된 경우**에만 배포를 진행합니다.
- CI가 실패한 경우 CD 파이프라인은 실행되지 않아 검증되지 않은 코드의 배포를 원천적으로 차단할 수 있습니다.

**2) 아티팩트 다운로드**

- CI 단계에서 생성된 빌드 산출물을 GitHub Actions의 아티팩트 저장소에서 다운로드합니다.
- 각 브랜치와 커밋 SHA를 기준으로 명명된 아티팩트를 정확히 식별하여 가져옵니다.
    - Frontend: `frontend-build-{branch}-{commit_sha}`
    - Backend: `backend-jar-{branch}-{commit_sha}`
    - AI Backend: `ai-backend-{branch}-{commit_sha}`
- 다운로드 후 `ls -la` 명령으로 파일 목록을 출력하여 아티팩트 무결성을 1차 확인합니다.

**3) 환경별 승인 프로세스**

- **Dev 환경**: 별도 승인 없이 자동으로 배포가 진행됩니다.
- **Production 환경**: GitHub Environment의 `Required reviewers` 설정을 통해 수동 승인을 대기합니다.
    - 승인 권한자가 배포 내역을 검토하고 승인해야만 배포가 진행됩니다.
    - 승인 과정에서 배포 대상 커밋, 변경 사항, 영향 범위를 확인할 수 있습니다.

**4) 백업 생성 (Production 환경)**

- 배포 전 현재 운영 중인 버전을 백업 디렉토리에 자동으로 저장합니다.
- 타임스탬프를 활용하여 백업 파일명을 생성하며, 최근 5개의 백업만 유지합니다.
- Backend의 경우 `app_{TIMESTAMP}.jar` 형식으로 JAR 파일을 백업합니다.
- AI Backend와 Frontend는 전체 디렉토리를 압축하여 백업하되, venv, logs 등 불필요한 파일은 제외합니다.

### 5.2 배포 실행 단계

배포 실행 단계는 준비된 아티팩트를 서버에 전송하고 애플리케이션을 실제로 구동하는 과정입니다.

**1) 서버 파일 전송**

- `appleboy/scp-action`을 사용하여 SSH 프로토콜을 통해 빌드 산출물을 서버에 전송합니다.
- 전송 경로는 임시 디렉토리(`/tmp`)를 사용하여 배포 중 기존 서비스에 영향을 주지 않도록 합니다.
- 전송 시 SSH 키 인증을 사용하며, 환경별로 분리된 시크릿을 활용합니다.

**2) 애플리케이션 종료**

- 배포 스크립트(`deploy.sh`)를 통해 기존 프로세스를 graceful하게 종료합니다.
- `lsof -ti:PORT` 명령으로 포트를 점유하고 있는 프로세스를 식별합니다.
- `kill -15` (SIGTERM) 시그널을 전송하여 정상 종료를 시도하고, 5초간 대기합니다.
- 강제 종료가 필요한 경우를 대비해 타임아웃 후 `kill -9` 명령을 사용할 수 있습니다.

**3) 파일 교체 및 권한 설정**

**Backend 배포**

```yaml
# JAR 파일 교체
mv /tmp/backend-deploy/*.jar $APP_DIR/app.jar

# 애플리케이션 시작
nohup java -jar app.jar > logs/application.log 2>&1 &
```

**Frontend 배포**

```yaml
# 기존 파일 삭제 및 새 파일 배치
sudo rm -rf $BUILD_DIR/dev/*
sudo mkdir -p $BUILD_DIR/dev
sudo mv /tmp/frontend-deploy-dev/* $BUILD_DIR/dev/

# 웹 서버 권한 설정
sudo chown -R www-data:www-data $BUILD_DIR/dev
```

**AI Backend 배포**

```yaml
# 코드 압축 해제
tar -xzf /tmp/ai-backend-deploy/ai-backend.tar.gz

# 환경 변수 파일 생성
cat > .env << 'EOF'
ENVIRONMENT=production
DATABASE_URL=$PROD_DATABASE_URL
API_KEY=$PROD_API_KEY
OPENAI_API_KEY=$PROD_OPENAI_API_KEY
EOF

# 가상환경 활성화 및 의존성 설치
source venv/bin/activate
pip install -r requirements.txt

# 애플리케이션 시작
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > logs/application.log 2>&1 &
```

**4) 웹 서버 재구성 (Frontend)**

- Nginx 설정 파일 문법을 검증합니다: `sudo nginx -t`
- 검증이 성공하면 Nginx를 리로드합니다: `sudo systemctl reload nginx`
- 리로드를 통해 무중단으로 새 설정을 적용할 수 있습니다.

### 5.3 배포 후 검증 단계

배포 실행 후 애플리케이션이 정상적으로 동작하는지 확인하는 단계입니다.

**1) 대기 시간 설정**

- 애플리케이션 시작 후 10초간 대기하여 초기화 과정을 완료하도록 합니다.
- 대기 시간은 애플리케이션 특성에 따라 조정할 수 있습니다.

**2) 헬스체크 수행**

**Backend 헬스체크**

```yaml
curl -f http://localhost:8080/actuator/health || curl -f http://localhost:8080/health
```

- Spring Boot Actuator의 `/actuator/health` 엔드포인트를 우선적으로 확인합니다.
- 대체 엔드포인트로 `/health`를 제공하여 이중 검증을 수행합니다.

**Frontend 헬스체크**

```yaml
curl -f http://localhost/dev
```

- 정적 파일이 정상적으로 제공되는지 HTTP 요청을 통해 확인합니다.
- HTTP 200 응답을 받으면 배포가 성공한 것으로 판단합니다.

**AI Backend 헬스체크**

```yaml
curl -f http://localhost:8000/health || curl -f http://localhost:8000/docs
```

- FastAPI의 헬스체크 엔드포인트를 확인합니다.
- 대체 경로로 `/docs` (Swagger UI)의 접근 가능 여부를 검증합니다.

**3) 헬스체크 결과 판정**

- `curl -f` 옵션을 통해 HTTP 오류 코드(4xx, 5xx)를 실패로 처리합니다.
- 헬스체크가 성공하면 `exit 0`으로 배포 성공을 반환합니다.
- 헬스체크가 실패하면 `exit 1`로 배포 실패를 반환하고, 롤백 프로세스가 자동으로 시작됩니다.

**4) 배포 알림 발송**

- Discord Webhook을 통해 배포 결과를 팀원에게 즉시 통지합니다.
- 알림에는 다음과 같은 정보가 포함됩니다:
    - 배포 성공/실패 여부
    - 대상 브랜치 및 환경
    - 커밋 SHA 및 배포자 정보
    - CD 로그 링크 및 서비스 URL

### 5.4 실패 감지 및 대응 흐름

배포 과정 중 문제가 발생했을 때 신속하게 대응하여 서비스 안정성을 확보합니다.

**1) 실패 감지 시점**

- 헬스체크 실패: 애플리케이션이 정상적으로 응답하지 않는 경우
- 배포 스크립트 오류: 파일 전송, 프로세스 종료, 시작 과정에서 발생하는 오류
- 타임아웃: 애플리케이션 시작이 지정된 시간 내에 완료되지 않은 경우

**2) 자동 롤백 트리거 (Production)**

```yaml
- name: Rollback on Failure
  if: failure()
  uses: appleboy/ssh-action@v1.0.0
  with:
    script: |
      cd $APP_DIR
      ./rollback.sh
```

- GitHub Actions의 `if: failure()` 조건을 통해 이전 단계가 실패하면 자동으로 롤백 스크립트를 실행합니다.
- 롤백은 Production 환경에만 적용되며, Dev 환경은 빠른 수정을 위해 롤백하지 않습니다.

**3) 롤백 실행 절차**

**Backend 롤백**

```yaml
# 최신 백업 파일 식별
LATEST_JAR=$(ls -t $BACKUP_DIR/app_*.jar | head -1)

# 백업이 없는 경우 중단
if [ -z "$LATEST_JAR" ]; then
    echo "❌ No backup found"
    exit 1
fi

# 백업된 JAR로 복원
cp $LATEST_JAR ./app.jar

# 배포 스크립트 재실행
./deploy.sh
```

**AI Backend 롤백**

```yaml
# 최신 백업 압축 파일 식별
LATEST_BACKUP=$(ls -t $BACKUP_DIR/ai-backend_*.tar.gz | head -1)

# 현재 코드 삭제 (venv 제외)
find . -maxdepth 1 ! -name 'venv' ! -name 'logs' ! -name '.' ! -name '..' -exec rm -rf {} +

# 백업 복원
tar -xzf $LATEST_BACKUP

# 배포 스크립트 재실행
./deploy.sh
```

**Frontend 롤백**

```yaml
# 최신 백업 압축 파일 식별
LATEST_BACKUP=$(ls -t $BACKUP_DIR/backup_*.tar.gz | head -1)

# 복원용 디렉토리 생성
RESTORE_DIR=${BUILD_DIR}_restore_$(date +%Y%m%d_%H%M%S)
sudo tar -xzf $LATEST_BACKUP -C $RESTORE_DIR

# 심볼릭 링크 업데이트
sudo ln -sfn $RESTORE_DIR ${BUILD_DIR}_new
sudo mv -Tf ${BUILD_DIR}_new $BUILD_DIR

# Nginx 리로드
sudo systemctl reload nginx
```

**4) 롤백 검증**

- 롤백 후 동일한 헬스체크 절차를 수행하여 서비스가 정상적으로 복구되었는지 확인합니다.
- 롤백이 실패하면 즉시 팀원에게 긴급 알림을 발송하고 수동 개입을 요청합니다.

**5) 장애 전파 방지 설계**

- **환경 격리**: Dev 환경의 장애가 Production 환경에 영향을 주지 않도록 완전히 분리된 인프라를 사용합니다.
- **단계적 배포**: Dev → Production 순서로 배포하여 문제를 사전에 감지할 수 있습니다.
- **수동 승인**: Production 배포 전 승인 단계를 통해 의도하지 않은 배포를 차단합니다.
- **백업 보존**: 최근 5개의 백업을 유지하여 여러 버전으로 롤백할 수 있도록 합니다.
- **즉시 알림**: 배포가 실패하면 Discord를 통해 즉각 통지하여 빠른 대응을 가능하게 합니다.

---

### 6. **CD 도입 효과 및 향후 개선**

**6.1 배포 프로세스 변화 요약**

CD 도입 전후의 배포 프로세스를 비교하면 다음과 같은 변화를 확인할 수 있습니다.

**CD 도입 이전 (수동 배포)**

| 단계 | 소요 시간 | 주요 작업 | 문제점 |
| --- | --- | --- | --- |
| 빌드 | 5~10분 | 로컬 환경에서 수동 빌드 실행 | 환경 차이로 인한 빌드 실패 가능 |
| 파일 전송 | 2~5분 | FTP/SCP로 파일 수동 업로드 | 전송 누락 및 권한 오류 발생 |
| 서버 접속 | 1~2분 | SSH 접속 및 경로 이동 | 접속 정보 관리 부담 |
| 프로세스 관리 | 3~5분 | 수동으로 프로세스 종료 및 시작 | 포트 충돌, 프로세스 미종료 문제 |
| 검증 | 2~5분 | 브라우저/Postman으로 수동 테스트 | 검증 누락 가능성 |
| **총 소요 시간** | **15~30분** | - | 담당자 의존적, 일관성 부족 |

**CD 도입 이후 (자동 배포)**

| 단계 | 소요 시간 | 주요 작업 | 개선 효과 |
| --- | --- | --- | --- |
| CI 완료 대기 | 3~5분 | CI 파이프라인 자동 실행 | 검증된 빌드 산출물 보장 |
| 아티팩트 전송 | 1~2분 | GitHub Actions를 통한 자동 전송 | 파일 누락 없음, 일관된 전송 |
| 자동 배포 실행 | 2~3분 | 스크립트 기반 자동 배포 | 사람의 실수 제거, 재현 가능 |
| 헬스체크 | 10초~1분 | 자동 검증 및 롤백 | 배포 실패 즉시 감지 및 복구 |
| 알림 발송 | 즉시 | Discord 자동 알림 | 실시간 상황 공유 |
| **총 소요 시간** | **7~12분** | - | 50% 이상 시간 단축, 무인 배포 가능 |

아래와 같은 도입 효과를 갖고 있습니다.

- 배포 절차가 코드로 정의되어 매번 동일한 방식으로 실행됩니다.
- 모든 배포 이력이 GitHub Actions 로그에 기록되어 문제 발생 시 원인 파악이 용이합니다.
- 자동 롤백 메커니즘을 통해 배포 실패 시 즉시 이전 버전으로 복구됩니다.

### 8.3 향후 고도화 방향

**1) 배포 전략 고도화**

**Blue-Green 배포**

두 개의 독립된 운영 환경을 유지하면서 새 버전을 배포하고, 검증 후 트래픽을 전환하는 방식입니다.

- **장점**: 완전한 무중단 배포, 매우 빠른 롤백, 충분한 검증 시간 확보
- **단점**: 2배의 인프라 리소스 필요, 데이터베이스 스키마 변경 시 호환성 관리 복잡

**Canary 배포**

새 버전을 일부 사용자(5~10%)에게만 먼저 배포하여 문제를 조기에 발견하는 방식입니다.

- **장점**: 위험 최소화, 실제 사용자 환경에서 검증, 영향 범위 제한
- **단점**: 구현 복잡도 높음, 모니터링 시스템 필수

**Rolling 배포**

여러 서버에 순차적으로 배포하여 전체 서비스 중단 없이 업데이트하는 방식입니다.

- **장점**: 추가 리소스 불필요, 무중단 배포 가능
- **단점**: 롤백 시간 김, 배포 중 버전 혼재

**배포 전략 비교**

| 배포 전략 | 무중단 | 롤백 속도 | 리소스 | 복잡도 | 적합한 경우 |
| --- | --- | --- | --- | --- | --- |
| 현재 방식 | X | 빠름 | 낮음 | 낮음 | 초기 단계, 단일 서버 |
| Blue-Green | O | 매우 빠름 | 높음 | 중간 | 안정성 최우선 |
| Canary | O | 빠름 | 중간 | 높음 | 점진적 검증 필요 |
| Rolling | O | 느림 | 낮음 | 중간 | 다중 서버 환경 |

---

**2) 관측성(Observability) 강화**

**로그 중앙화**

여러 서버의 로그를 중앙 집중식 시스템(ELK Stack 또는 Loki + Grafana)에서 관리합니다.

- **수집 대상**: 애플리케이션 로그, 웹 서버 로그, 시스템 로그, CI/CD 로그
- **기대 효과**: 통합 검색/분석, 배포 전후 비교, 자동 알림, 장기 보관

**메트릭 모니터링**

Prometheus + Grafana를 활용하여 핵심 지표를 실시간으로 수집하고 시각화합니다.

**수집할 메트릭**

- 애플리케이션: API 응답 시간, 처리량, 에러율, 활성 사용자 수
- 인프라: CPU/메모리/디스크 사용률, 네트워크 트래픽
- 배포: 배포 성공률, 평균 배포 시간, 롤백 빈도

**배포 추적**: 그래프에 배포 시점을 표시하여 배포 전후 메트릭 변화를 시각적으로 확인합니다.

**애플리케이션 성능 모니터링 (APM)**

코드 레벨에서 성능 병목을 파악합니다.

- **도구**: New Relic, DataDog, Elastic APM, Scouter
- **기능**: 트랜잭션 추적, 느린 쿼리 감지, 외부 API 모니터링, 에러 추적

**알림 체계 개선**

심각도에 따라 다양한 채널로 알림을 전송합니다.

| 레벨 | 채널 | 예시 |
| --- | --- | --- |
| INFO | Discord (일반) | 배포 완료 |
| WARNING | Discord (경고) | CPU 80% 초과 |
| ERROR | Discord + Slack + Email | 배포 실패 |
| CRITICAL | 모든 채널 + SMS | 서비스 완전 중단 |

**기대 효과**: 심각도별 적절한 대응, 중요 알림 놓치지 않음, 알림 피로도 감소

---

**4) 추가 고려 사항**

- **데이터베이스 마이그레이션 자동화**: Flyway/Liquibase를 활용하여 스키마 변경을 배포와 함께 자동 처리
- **피처 플래그**: 코드 배포 없이 특정 기능을 켜고 끌 수 있는 토글 기능
- **인프라 코드화**: Terraform/Ansible로 서버 설정을 코드로 관리하여 환경 복제 용이
- **보안 스캔 자동화**: 배포 전 자동으로 보안 취약점을 스캔하여 차단
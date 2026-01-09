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
        workflows: ["Frontend CI"]  # CI 워크플로우 이름과 정확히 일치해야 함
        types:
          - completed
        branches:
          - dev
          - main
    
    env:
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
          
          - name: Create Backup on Server
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                BACKUP_DIR=/home/ubuntu/backups/frontend
                TIMESTAMP=$(date +%Y%m%d_%H%M%S)
                mkdir -p $BACKUP_DIR
                
                if [ -d "${{ env.BUILD_DIR }}" ] && [ "$(ls -A ${{ env.BUILD_DIR }})" ]; then
                  sudo tar -czf $BACKUP_DIR/backup_$TIMESTAMP.tar.gz -C ${{ env.BUILD_DIR }} .
                  echo "Backup created: backup_$TIMESTAMP.tar.gz"
                fi
                
                ls -t $BACKUP_DIR/backup_*.tar.gz | tail -n +6 | xargs -r rm
          
          - name: Deploy to Production Server
            uses: appleboy/scp-action@v0.1.4
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              source: "build/*"
              target: "/tmp/frontend-deploy-prod"
              strip_components: 1
          
          - name: Move files and reload Nginx
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                TIMESTAMP=$(date +%Y%m%d_%H%M%S)
                NEW_DIR=${{ env.BUILD_DIR }}_$TIMESTAMP
                
                sudo mkdir -p $NEW_DIR
                sudo mv /tmp/frontend-deploy-prod/* $NEW_DIR/
                sudo chown -R www-data:www-data $NEW_DIR
                
                sudo ln -sfn $NEW_DIR ${{ env.BUILD_DIR }}_new
                sudo mv -Tf ${{ env.BUILD_DIR }}_new ${{ env.BUILD_DIR }}
                
                sudo nginx -t && sudo systemctl reload nginx
                
                echo "Performing health check..."
                for i in {1..15}; do
                  if curl -f http://localhost; then
                    echo "✅ Frontend is accessible"
                    break
                  fi
                  if [ $i -eq 15 ]; then
                    echo "❌ Health check failed"
                    exit 1
                  fi
                  sleep 2
                done
                
                ls -dt ${{ env.BUILD_DIR }}_* 2>/dev/null | tail -n +4 | xargs -r sudo rm -rf
                echo "✅ Production deployment completed successfully"
          
          - name: Rollback on Failure
            if: failure()
            uses: appleboy/ssh-action@v1.0.0
            with:
              host: ${{ secrets.PROD_SERVER_HOST }}
              username: ${{ secrets.PROD_SERVER_USER }}
              key: ${{ secrets.PROD_SERVER_SSH_KEY }}
              script: |
                echo "⚠️ Deployment failed, initiating rollback..."
                
                BACKUP_DIR=/home/ubuntu/backups/frontend
                LATEST_BACKUP=$(ls -t $BACKUP_DIR/backup_*.tar.gz 2>/dev/null | head -1)
                
                if [ -z "$LATEST_BACKUP" ]; then
                  echo "❌ No backup found for rollback"
                  exit 1
                fi
                
                FAILED_DIR=$(readlink -f ${{ env.BUILD_DIR }})
                
                RESTORE_DIR=${{ env.BUILD_DIR }}_restore_$(date +%Y%m%d_%H%M%S)
                sudo mkdir -p $RESTORE_DIR
                sudo tar -xzf $LATEST_BACKUP -C $RESTORE_DIR
                sudo chown -R www-data:www-data $RESTORE_DIR
                
                sudo ln -sfn $RESTORE_DIR ${{ env.BUILD_DIR }}_new
                sudo mv -Tf ${{ env.BUILD_DIR }}_new ${{ env.BUILD_DIR }}
                
                sudo systemctl reload nginx
                
                if [ -d "$FAILED_DIR" ]; then
                  sudo rm -rf "$FAILED_DIR"
                fi
                
                echo "✅ Rollback completed using: $LATEST_BACKUP"
          
          - name: Send Discord notification
            if: always()
            uses: tsickert/discord-webhook@v5.3.0
            with:
              webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
              username: "Frontend CD Bot"
              avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
              embed-title: "${{ success() && '✅ Frontend Production 배포 성공' || '❌ Frontend Production 배포 실패' }}"
              embed-description: |
                **브랜치:** `main`
                **커밋:** `${{ github.event.workflow_run.head_sha }}`
                **배포자:** ${{ github.event.workflow_run.head_commit.author.name }}
                
                ${{ failure() && '자동으로 이전 버전으로 롤백되었습니다.' || '' }}
                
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
              script: |
                cd ${{ env.APP_DIR }}
                
                # 현재 코드 삭제 (venv, logs 제외)
                find . -maxdepth 1 ! -name 'venv' ! -name 'logs' ! -name 'deploy.sh' ! -name 'rollback.sh' ! -name '.' ! -name '..' -exec rm -rf {} +
                
                # 새 코드 압축 해제
                tar -xzf /tmp/ai-backend-deploy/ai-backend.tar.gz
                
                # .env 파일 생성
                cat > .env << 'EOF'
                ENVIRONMENT=development
                DATABASE_URL=${{ secrets.DEV_DATABASE_URL }}
                API_KEY=${{ secrets.DEV_API_KEY }}
                OPENAI_API_KEY=${{ secrets.DEV_OPENAI_API_KEY }}
                EOF
                
                # 배포 스크립트 실행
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
                
                # .env 파일 생성
                cat > .env << 'EOF'
                ENVIRONMENT=production
                DATABASE_URL=${{ secrets.PROD_DATABASE_URL }}
                API_KEY=${{ secrets.PROD_API_KEY }}
                OPENAI_API_KEY=${{ secrets.PROD_OPENAI_API_KEY }}
                EOF
                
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
    # /home/ubuntu/app/ai-backend/deploy.sh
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
    
    echo "Starting application..."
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
    # /home/ubuntu/app/ai-backend/rollback.sh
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
            
- 배포 준비 단계
- 배포 실행 단계
- 배포 후 검증 단계
- 트래픽 전환 방식
- 실패 감지 및 대응 흐름

---

### 6. 롤백 및 장애 대응 전략

- 배포 실패 시 대응 방식
- 자동 / 수동 롤백 전략
- 이전 버전 복구 절차
- 장애 전파 방지 설계

---

### 7. 배포 검증 · 모니터링 · 알림

- 헬스 체크 방식
- 배포 후 검증 기준
- 배포 성공/실패 알림
- CI/CD 연계 알림 흐름

---

### 8. CD 도입 효과 및 향후 개선

- 배포 프로세스 변화 요약
- 배포 속도 및 안정성 개선 효과
- 향후 고도화 방향
    - 완전 자동 배포
    - 배포 전략 고도화
    - 관측성(Observability) 강화
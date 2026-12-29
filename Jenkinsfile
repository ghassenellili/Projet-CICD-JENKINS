pipeline {
    // Feature 13: Build on agents (controller has 0 executors; each stage declares its own agent label)
    agent none

    // Bonus: Timeouts and retries (pipeline timeout)
    options {
        timeout(time: 15, unit: 'MINUTES')
    }

    // Bonus: poll GitHub every ~5 minutes and build when a new commit is found
    triggers {
        pollSCM('H/5 * * * *')
    }

    // Feature 5: Parameters (DEPLOY_ENV + one more parameter of your choice)
    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['staging', 'production'],
            description: 'Target deployment environment'
        )
        string(
            name: 'SLO_TARGET',
            defaultValue: '99.9',
            description: 'Default SLO target percentage'
        )
    }

    environment {
        APP_NAME      = 'error-budget-calculator'
        APP_VERSION   = "1.0.${BUILD_NUMBER}"
        DOCKER_REPO   = 'ghassenellili123/error-budget-calculator'
        IMAGE_TAG     = "${DOCKER_REPO}:${APP_VERSION}"
    }

    stages {
        // Feature 2: Build (create build folders and install dependencies)
        stage('Build') {
            agent { label 'python' }
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            python3 -m venv .venv
                            . .venv/bin/activate
                            pip install --upgrade pip
                            pip install -r requirements.txt
                            mkdir -p build/test-results build/dist
                            echo "${APP_NAME}-${APP_VERSION}" > build/dist/version.txt
                            tar -czf build/dist/${APP_NAME}-${APP_VERSION}.tar.gz app/ requirements.txt Dockerfile
                        '''
                    } else {
                        bat '''
                            python -m venv .venv
                            call .venv\\Scripts\\activate.bat
                            python -m pip install --upgrade pip
                            pip install -r requirements.txt
                            if not exist build\\test-results mkdir build\\test-results
                            if not exist build\\dist mkdir build\\dist
                            echo %APP_NAME%-%APP_VERSION% > build\\dist\\version.txt
                            tar -czf build\\dist\\%APP_NAME%-%APP_VERSION%.tar.gz app requirements.txt Dockerfile
                        '''
                    }
                }
                // Feature 13: Stash build artifact so it can be transferred to another agent via unstash
                stash name: 'app-bundle', includes: 'build/dist/**'
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Feature 3: Tests in parallel (>= 5 unit tests and >= 2 HTTP tests)
        stage('Tests') {
            parallel {
                stage('Unit tests') {
                    agent { label 'python' }
                    steps {
                        script {
                            if (isUnix()) {
                                sh '''
                                    python3 -m venv .venv
                                    . .venv/bin/activate
                                    pip install -q -r requirements.txt
                                    mkdir -p build/test-results
                                    python -m pytest tests/test_unit.py --junitxml=build/test-results/unit-report.xml || true
                                '''
                            } else {
                                bat '''
                                    python -m venv .venv
                                    call .venv\\Scripts\\activate.bat
                                    pip install -q -r requirements.txt
                                    if not exist build\\test-results mkdir build\\test-results
                                    python -m pytest tests/test_unit.py --junitxml=build/test-results/unit-report.xml || exit /b 0
                                '''
                            }
                        }
                    }
                    post {
                        always {
                            // Feature 4: Test reports (junit publishes XML reports; failing test marks build UNSTABLE/yellow)
                            junit 'build/test-results/unit-report.xml'
                            stash name: 'unit-report', includes: 'build/test-results/unit-report.xml'
                            cleanWs()
                        }
                    }
                }
                stage('HTTP tests') {
                    agent { label 'python' }
                    steps {
                        script {
                            if (isUnix()) {
                                sh '''
                                    python3 -m venv .venv
                                    . .venv/bin/activate
                                    pip install -q -r requirements.txt
                                    mkdir -p build/test-results
                                    python -m pytest tests/test_http.py --junitxml=build/test-results/http-report.xml || true
                                '''
                            } else {
                                bat '''
                                    python -m venv .venv
                                    call .venv\\Scripts\\activate.bat
                                    pip install -q -r requirements.txt
                                    if not exist build\\test-results mkdir build\\test-results
                                    python -m pytest tests/test_http.py --junitxml=build/test-results/http-report.xml || exit /b 0
                                '''
                            }
                        }
                    }
                    post {
                        always {
                            // Feature 4: Test reports (junit publishes XML reports; failing test marks build UNSTABLE/yellow)
                            junit 'build/test-results/http-report.xml'
                            stash name: 'http-report', includes: 'build/test-results/http-report.xml'
                            cleanWs()
                        }
                    }
                }
            }
        }

        // Feature 6: Artifacts (archive build output and test reports with fingerprint)
        stage('Package') {
            agent { label 'python' }
            steps {
                unstash 'app-bundle'
                unstash 'unit-report'
                unstash 'http-report'
                archiveArtifacts artifacts: 'build/dist/*.tar.gz, build/dist/version.txt, build/test-results/*.xml',
                                 fingerprint: true
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Feature 7: Docker image (built ONLY if the build is green; tag = 1.0.${BUILD_NUMBER}, never latest)
        stage('Docker image') {
            agent { label 'docker' }
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                // Feature 13: Unstash artifact produced on the python agent onto the docker agent
                unstash 'app-bundle'
                script {
                    if (isUnix()) {
                        sh '''
                            cat build/dist/version.txt
                            DOCKER_BUILDKIT=0 docker build --pull=false -t "${IMAGE_TAG}" .
                        '''
                    } else {
                        bat """
                            type build\\dist\\version.txt
                            set DOCKER_BUILDKIT=0
                            docker build --pull=false -t ${IMAGE_TAG} .
                        """
                    }
                }
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Bonus 1: Security scan with Trivy before push (CRITICAL flaw stops the pipeline, uses cache volume)
        stage('Security scan (Trivy)') {
            agent { label 'docker' }
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                script {
                    if (isUnix()) {
                        sh """
                            docker run --rm \
                                -v /var/run/docker.sock:/var/run/docker.sock \
                                -v trivy-cache:/root/.cache/ \
                                aquasec/trivy:latest image \
                                --exit-code 1 \
                                --severity CRITICAL \
                                ${IMAGE_TAG}
                        """
                    } else {
                        bat """
                            docker run --rm -v //var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:latest image --exit-code 1 --severity CRITICAL ${IMAGE_TAG}
                        """
                    }
                }
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Feature 8 + Bonus 2: Push to Docker Hub (withCredentials + Read & Write token + retry(3))
        // Compatible with both collaborators on ghassenellili123/error-budget-calculator (ghassenellili123 & aminezalila)
        stage('Push') {
            agent { label 'docker' }
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-token',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    retry(3) {
                        script {
                            if (isUnix()) {
                                sh '''
                                    set -e
                                    export DOCKER_CONFIG="${WORKSPACE}/.docker-cfg"
                                    mkdir -p "$DOCKER_CONFIG"
                                    echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                                    docker push "${IMAGE_TAG}"
                                    docker logout
                                    rm -rf "$DOCKER_CONFIG"
                                '''
                            } else {
                                powershell '''
                                    $ErrorActionPreference = 'Continue'
                                    $cfgDir = Join-Path $env:WORKSPACE ".docker-cfg"
                                    New-Item -ItemType Directory -Force -Path $cfgDir | Out-Null
                                    Set-Content -Path (Join-Path $cfgDir "config.json") -Value "{}" -Encoding Ascii

                                    $user = $env:DOCKER_USER.Trim()
                                    $token = $env:DOCKER_TOKEN.Trim()
                                    Write-Host "Logging into Docker Hub as collaborator '$user' to push $env:IMAGE_TAG..."

                                    docker --config "$cfgDir" login -u "$user" -p "$token" 2>&1 | ForEach-Object { Write-Host $_ }
                                    if ($LASTEXITCODE -ne 0) { throw "Docker login failed for user '$user' (exit code $LASTEXITCODE)" }

                                    docker --config "$cfgDir" push $env:IMAGE_TAG 2>&1 | ForEach-Object { Write-Host $_ }
                                    if ($LASTEXITCODE -ne 0) { throw "Docker push failed (exit code $LASTEXITCODE)" }

                                    docker --config "$cfgDir" logout 2>&1 | Out-Null
                                    Remove-Item -Recurse -Force $cfgDir -ErrorAction SilentlyContinue
                                '''
                            }
                        }
                    }
                }
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Feature 9: Deploy to staging (runs the image built above, never rebuilds; smoke test fails the stage on a wrong answer)
        stage('Deploy to staging') {
            agent { label 'docker' }
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                script {
                    if (isUnix()) {
                        // Agent runs in a container: the host is reached through host.docker.internal
                        sh '''
                            set -e
                            STAGING_URL="http://host.docker.internal:8081"

                            docker rm -f ebc-staging || true
                            docker run -d --name ebc-staging -p 8081:8080 "$IMAGE_TAG"

                            # Wait up to 20 s until /health answers exactly OK
                            READY=0
                            for i in $(seq 1 20); do
                                if [ "$(curl -fs "$STAGING_URL/health" || true)" = "OK" ]; then
                                    READY=1
                                    break
                                fi
                                sleep 1
                            done
                            if [ "$READY" != "1" ]; then
                                echo "Staging did not answer OK on /health within 20 s"
                                docker logs ebc-staging
                                exit 1
                            fi

                            # Smoke test: any wrong answer fails the stage
                            curl -fs "$STAGING_URL/health" | grep -x OK
                            curl -fs "$STAGING_URL/slo/downtime?slo=99.9&days=30" | grep -F '"allowed_downtime_minutes":43.2'

                            echo "Staging OK: ${STAGING_URL} (version ${APP_VERSION})"
                        '''
                    } else {
                        bat """
                            docker rm -f ebc-staging
                            exit /b 0
                        """
                        bat """
                            docker run -d --name ebc-staging -p 8081:8080 ${IMAGE_TAG}
                        """
                        powershell '''
                            $ErrorActionPreference = 'Stop'
                            $url = "http://localhost:8081"

                            # Wait up to 20 s until /health answers exactly OK
                            $ready = $false
                            for ($i = 0; $i -lt 20; $i++) {
                                try {
                                    $r = Invoke-WebRequest -UseBasicParsing -Uri "$url/health"
                                    if ($r.Content.Trim() -ceq 'OK') { $ready = $true; break }
                                } catch { }
                                Start-Sleep -Seconds 1
                            }
                            if (-not $ready) { throw "Staging did not answer OK on /health within 20 s" }

                            # Smoke test: any wrong answer fails the stage
                            $health = (Invoke-WebRequest -UseBasicParsing -Uri "$url/health").Content.Trim()
                            if ($health -cne 'OK') { throw "/health returned '$health' instead of 'OK'" }
                            $slo = (Invoke-WebRequest -UseBasicParsing -Uri "$url/slo/downtime?slo=99.9&days=30").Content
                            if (-not $slo.Contains('"allowed_downtime_minutes":43.2')) { throw "/slo/downtime returned an unexpected answer: $slo" }

                            Write-Host "Staging OK: $url (version $env:APP_VERSION)"
                        '''
                    }
                }
            }
            post {
                always {
                    cleanWs()
                }
            }
        }

        // Feature 10: Deploy to production (manual approval, then the SAME image as staging, never rebuilt)
        stage('Deploy to production') {
            agent { label 'docker' }
            when {
                beforeAgent true
                allOf {
                    expression { params.DEPLOY_ENV == 'production' }
                    expression { currentBuild.currentResult == 'SUCCESS' }
                }
            }
            input {
                message 'Deploy error-budget-calculator to production?'
                ok 'Deploy'
            }
            steps {
                script {
                    if (isUnix()) {
                        // Agent runs in a container: the host is reached through host.docker.internal
                        sh '''
                            set -e
                            PROD_URL="http://host.docker.internal:8082"

                            docker rm -f ebc-prod || true
                            docker run -d --name ebc-prod -p 8082:8080 "$IMAGE_TAG"

                            # Wait up to 20 s until /health answers exactly OK
                            READY=0
                            for i in $(seq 1 20); do
                                if [ "$(curl -fs "$PROD_URL/health" || true)" = "OK" ]; then
                                    READY=1
                                    break
                                fi
                                sleep 1
                            done
                            if [ "$READY" != "1" ]; then
                                echo "Production did not answer OK on /health within 20 s"
                                docker logs ebc-prod
                                exit 1
                            fi

                            # Smoke test: any wrong answer fails the stage
                            curl -fs "$PROD_URL/health" | grep -x OK

                            echo "Production OK: ${PROD_URL} (version ${APP_VERSION})"
                        '''
                    } else {
                        bat """
                            docker rm -f ebc-prod
                            exit /b 0
                        """
                        bat """
                            docker run -d --name ebc-prod -p 8082:8080 ${IMAGE_TAG}
                        """
                        powershell '''
                            $ErrorActionPreference = 'Stop'
                            $url = "http://localhost:8082"

                            # Wait up to 20 s until /health answers exactly OK
                            $ready = $false
                            for ($i = 0; $i -lt 20; $i++) {
                                try {
                                    $r = Invoke-WebRequest -UseBasicParsing -Uri "$url/health"
                                    if ($r.Content.Trim() -ceq 'OK') { $ready = $true; break }
                                } catch { }
                                Start-Sleep -Seconds 1
                            }
                            if (-not $ready) { throw "Production did not answer OK on /health within 20 s" }

                            # Smoke test: any wrong answer fails the stage
                            $health = (Invoke-WebRequest -UseBasicParsing -Uri "$url/health").Content.Trim()
                            if ($health -cne 'OK') { throw "/health returned '$health' instead of 'OK'" }

                            Write-Host "Production OK: $url (version $env:APP_VERSION)"
                        '''
                    }
                }
            }
            post {
                always {
                    cleanWs()
                }
            }
        }
    }

    // Feature 11: email notifications (Mailpit) — cleanWs() runs in each stage's post block because top-level agent is none
    post {
        success {
            script {
                def deployedUrls = "Staging: http://localhost:8081"
                if (params.DEPLOY_ENV == 'production') {
                    deployedUrls += "\nProduction: http://localhost:8082"
                }
                emailext(
                    to: 'team@lab.local',
                    subject: "${APP_NAME} ${APP_VERSION} deployed (${params.DEPLOY_ENV})",
                    body: "Build: ${env.BUILD_URL}\nImage: ${IMAGE_TAG}\n${deployedUrls}"
                )
            }
        }
        unstable {
            emailext(
                to: 'team@lab.local',
                subject: "UNSTABLE: ${APP_NAME} ${APP_VERSION}",
                body: "Tests failed: ${env.BUILD_URL}testReport/",
                attachLog: true
            )
        }
        failure {
            emailext(
                to: 'team@lab.local',
                subject: "FAILURE: ${APP_NAME} ${APP_VERSION}",
                body: "Build broken: ${env.BUILD_URL}console",
                attachLog: true
            )
        }
    }
}

def remoteLinux(String host, String user, String command) {
    return sh(
        script: "ssh -i /home/jenkins/.ssh/id_ed25519 -o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=10 ${user}@${host} '${command}'",
        returnStdout: true
    ).trim()
}
def remotePs(String host, String user, String psScript) {
    def encoded = java.util.Base64.getEncoder()
        .encodeToString(psScript.getBytes("UTF-16LE"))

    return sh(
        script: "ssh -i /home/jenkins/.ssh/id_ed25519 -o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=10 ${user}@${host} powershell.exe -NoProfile -NonInteractive -EncodedCommand ${encoded}",
        returnStdout: true
    ).trim()
}

pipeline {
    agent {
        label 'docker-linux'
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 40, unit: 'MINUTES')
    }

    triggers {
        cron('0 7 * * *')
    }

    environment {
        KUKA_HOST = '192.168.1.116'
        KUKA_USER = 'vboxuser'
        TUTA_HOST = '192.168.1.114'
        TUTA_USER = 'vboxuser'
    }

    stages {

        stage('Check Docker Linux Agent') {
            steps {
                echo 'Checking Docker Linux Agent...'
                sh 'whoami'
                sh 'hostname'
                sh 'java -version'
                sh 'git --version'
                sh 'test -r /home/jenkins/.ssh/id_ed25519'
                echo 'SUCCESS: Linux agent is ready.'
            }
        }

        stage('Checkout Git') {
            steps {
                checkout scm
                sh 'git status'
                sh 'git branch'
                echo 'SUCCESS: Repository checked out.'
            }
        }

        stage('Check Kuka SSH Connection') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        'whoami'
                    )
                    echo "Connected Windows user: ${result}"
                }
            }
        }

        stage('Check Kuka Admin Rights') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $identity = [Security.Principal.WindowsIdentity]::GetCurrent()
                        $principal = New-Object Security.Principal.WindowsPrincipal($identity)
                        $isAdmin = $principal.IsInRole(
                            [Security.Principal.WindowsBuiltInRole]::Administrator
                        )

                        Write-Output "Administrator status: $isAdmin"

                        if (-not $isAdmin) {
                            throw "Kuka user does not have Administrator privileges!"
                        }
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Check Spooler') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $ErrorActionPreference = "Stop"
                        $service = Get-Service -Name Spooler
                        Write-Output "Spooler status: $($service.Status)"
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Stop Spooler') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $ErrorActionPreference = "Stop"

                        Set-Service -Name Spooler -StartupType Automatic
                        $service = Get-Service -Name Spooler

                        if ($service.Status -ne "Stopped") {
                            Stop-Service -Name Spooler -Force
                            $service = Get-Service -Name Spooler
                            $service.WaitForStatus(
                                [System.ServiceProcess.ServiceControllerStatus]::Stopped,
                                [TimeSpan]::FromSeconds(30)
                            )
                        }

                        if ((Get-Service Spooler).Status -ne "Stopped") {
                            throw "Spooler failed to stop!"
                        }

                        Write-Output "SUCCESS: Spooler stopped."
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Clean Print Queue') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $ErrorActionPreference = "Stop"

                        if ((Get-Service Spooler).Status -ne "Stopped") {
                            throw "Spooler must be stopped before cleaning!"
                        }

                        $cachePath = "$env:SystemRoot\\System32\\spool\\PRINTERS"

                        if (-not (Test-Path $cachePath)) {
                            throw "Print queue directory not found!"
                        }

                        $files = @(Get-ChildItem -Path $cachePath -Force -File)

                        if ($files.Count -gt 0) {
                            $files | Remove-Item -Force
                        }

                        Write-Output "SUCCESS: Print queue cleaned."
                        Write-Output "Deleted files: $($files.Count)"
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Start Spooler') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $ErrorActionPreference = "Stop"

                        Start-Service -Name Spooler
                        $service = Get-Service -Name Spooler
                        $service.WaitForStatus(
                            [System.ServiceProcess.ServiceControllerStatus]::Running,
                            [TimeSpan]::FromSeconds(30)
                        )

                        if ((Get-Service Spooler).Status -ne "Running") {
                            throw "Spooler failed to start!"
                        }

                        Write-Output "SUCCESS: Spooler is running."
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Save Pre-Reboot Event Record ID') {
    steps {
        script {
            env.KUKA_EVENT_RECORD_BEFORE = remotePs(
                env.KUKA_HOST,
                env.KUKA_USER,
                '$event = Get-WinEvent -LogName System -MaxEvents 1; Write-Output $event.RecordId'
            )
            echo "Previous System event RecordId: ${env.KUKA_EVENT_RECORD_BEFORE}"
        }
    }
        }

        stage('Restart Kuka') {
            steps {
                script {
                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $ErrorActionPreference = "Stop"

                        Write-Output "Sending Windows restart command..."

                        & "$env:SystemRoot\\System32\\shutdown.exe" /r /t 15 /f

                        if ($LASTEXITCODE -ne 0) {
                            throw "Windows restart command failed!"
                        }

                        Write-Output "SUCCESS: Restart command sent."
                        '''
                    )
                    echo result
                }
            }
        }

        stage('Wait for Kuka Reconnection') {
    options {
        timeout(time: 12, unit: 'MINUTES')
    }
    steps {
        echo 'Waiting for Kuka SSH to disconnect...'

        sh '''
            echo "Waiting for Windows shutdown..."

            disconnected=0

            for i in $(seq 1 60); do
                if ! ssh -i /home/jenkins/.ssh/id_ed25519 \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=yes \
                    -o ConnectTimeout=3 \
                    "$KUKA_USER@$KUKA_HOST" "echo SSH_READY" \
                    >/dev/null 2>&1; then

                    disconnected=1
                    echo "SUCCESS: Kuka SSH disconnected. Reboot started."
                    break
                fi

                echo "Waiting for shutdown... $i/60"
                sleep 2
            done

            if [ "$disconnected" -ne 1 ]; then
                echo "ERROR: Kuka did not disconnect. Reboot not detected."
                exit 1
            fi

            echo "Waiting for Kuka to boot..."

            for i in $(seq 1 72); do
                if ssh -i /home/jenkins/.ssh/id_ed25519 \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=yes \
                    -o ConnectTimeout=5 \
                    "$KUKA_USER@$KUKA_HOST" "echo SSH_READY" \
                    >/dev/null 2>&1; then

                    echo "SUCCESS: Kuka SSH connection restored."
                    exit 0
                fi

                echo "Kuka is booting... $i/72"
                sleep 10
            done

            echo "ERROR: Kuka did not reconnect within 12 minutes."
            exit 1
        '''
    }
}

        stage('Verify Kuka Reboot and Spooler') {
    steps {
        script {
            def beforeId = env.KUKA_EVENT_RECORD_BEFORE

            def verifyScript = '''
$ErrorActionPreference = "Stop"
$beforeId = [long]__BEFORE_ID__

$events = Get-WinEvent -FilterHashtable @{ LogName='System'; Id=1074,6006,6005 } -MaxEvents 100 |
    Where-Object { $_.RecordId -gt $beforeId } |
    Sort-Object RecordId

$restart = $events | Where-Object { $_.Id -eq 1074 } | Select-Object -First 1
if (-not $restart) { throw "No new reboot request event 1074 found!" }

$shutdown = $events | Where-Object { $_.Id -eq 6006 -and $_.RecordId -gt $restart.RecordId } | Select-Object -First 1
if (-not $shutdown) { throw "No clean shutdown event 6006 found!" }

$startup = $events | Where-Object { $_.Id -eq 6005 -and $_.RecordId -gt $shutdown.RecordId } | Select-Object -First 1
if (-not $startup) { throw "No startup event 6005 found after shutdown!" }

Write-Output "SUCCESS: Kuka reboot confirmed by Windows events."
Write-Output "Reboot requested: $($restart.TimeCreated)"
Write-Output "Shutdown recorded: $($shutdown.TimeCreated)"
Write-Output "Startup recorded: $($startup.TimeCreated)"

$deadline = (Get-Date).AddMinutes(3)
$running = $false
while ((Get-Date) -lt $deadline) {
    $service = Get-Service Spooler
    Write-Output "Spooler status: $($service.Status)"
    if ($service.Status -eq "Running") {
        $running = $true
        break
    }
    Start-Sleep -Seconds 5
}
if (-not $running) { throw "Spooler did not start after reboot!" }
Write-Output "SUCCESS: Spooler is running after reboot."
'''.replace('__BEFORE_ID__', beforeId)

            echo remotePs(env.KUKA_HOST, env.KUKA_USER, verifyScript)
        }
    }
}
stage('Check Tuta SSH') {
    steps {
        script {
            echo "Checking Tuta connection..."
            echo remoteLinux(env.TUTA_HOST, env.TUTA_USER, 'hostname')
        }
    }
}

stage('Check Tuta System') {
    steps {
        script {
            echo remoteLinux(env.TUTA_HOST, env.TUTA_USER, 'uptime')
            echo remoteLinux(env.TUTA_HOST, env.TUTA_USER, 'df -h /')
            echo remoteLinux(env.TUTA_HOST, env.TUTA_USER, 'systemctl is-system-running || true')
        }
    }
}

stage('Reboot Tuta') {
    steps {
        script {
            echo "Sending reboot command to Tuta..."

            sh """
                ssh -i /home/jenkins/.ssh/id_ed25519 \
                -o BatchMode=yes \
                -o StrictHostKeyChecking=yes \
                -o ConnectTimeout=10 \
                ${env.TUTA_USER}@${env.TUTA_HOST} \
                'sudo -n /usr/bin/systemctl reboot'
            """
        }
    }
}

stage('Wait for Tuta Reconnection') {
    steps {
        script {
            sh '''
                echo "Waiting for Tuta shutdown..."

                disconnected=0

                for i in $(seq 1 60); do
                    if ! ssh -i /home/jenkins/.ssh/id_ed25519 \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        -o ConnectTimeout=3 \
                        "$TUTA_USER@$TUTA_HOST" "hostname" \
                        >/dev/null 2>&1; then
                        disconnected=1
                        echo "SUCCESS: Tuta SSH disconnected."
                        break
                    fi
                    sleep 2
                done

                if [ "$disconnected" -ne 1 ]; then
                    echo "ERROR: Tuta did not disconnect."
                    exit 1
                fi

                echo "Waiting for Tuta startup..."

                for i in $(seq 1 60); do
                    if ssh -i /home/jenkins/.ssh/id_ed25519 \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        -o ConnectTimeout=5 \
                        "$TUTA_USER@$TUTA_HOST" "hostname" \
                        >/dev/null 2>&1; then
                        echo "SUCCESS: Tuta is online again."
                        exit 0
                    fi
                    sleep 5
                done

                echo "ERROR: Tuta did not reconnect."
                exit 1
            '''
        }
    }
}


stage('Verify Tuta Reboot') {
    steps {
        script {
            echo 'Verifying Tuta after reboot...'

            def hostname = remoteLinux(
                env.TUTA_HOST,
                env.TUTA_USER,
                'hostname'
            )

            def uptime = remoteLinux(
                env.TUTA_HOST,
                env.TUTA_USER,
                'uptime'
            )

            def disk = remoteLinux(
                env.TUTA_HOST,
                env.TUTA_USER,
                'df -h /'
            )

            if (hostname != 'Tuta') {
                error("Unexpected hostname: ${hostname}")
            }

            def systemStatus = 'starting'

            for (int i = 1; i <= 12; i++) {
                systemStatus = remoteLinux(
                    env.TUTA_HOST,
                    env.TUTA_USER,
                    'systemctl is-system-running || true'
                )

                echo "System status check ${i}/12: ${systemStatus}"

                if (systemStatus == 'running' ||
                    systemStatus == 'degraded') {
                    break
                }

                sleep(time: 10, unit: 'SECONDS')
            }

            if (!(systemStatus in ['running', 'degraded'])) {
                error("Tuta did not reach a stable state: ${systemStatus}")
            }

            echo "Hostname: ${hostname}"
            echo "Uptime: ${uptime}"
            echo "Disk status:\n${disk}"
            echo "System status: ${systemStatus}"
            echo 'SUCCESS: Tuta reboot verification completed.'
        }
    }
}


    }

   
post {
    success {
        echo 'SUCCESS: Infrastructure maintenance completed!'
    }

    failure {
        echo 'FAILED: Infrastructure maintenance failed. Check Console Output.'
    }

    always {
        echo 'Infrastructure maintenance pipeline finished.'
    }
}
}

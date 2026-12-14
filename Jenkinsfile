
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

        stage('Save Previous Boot Time') {
            steps {
                script {
                    env.KUKA_BOOT_BEFORE = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        '''
                        $boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
                        Write-Output $boot.ToUniversalTime().ToString("o")
                        '''
                    )

                    echo "Previous Kuka boot time: ${env.KUKA_BOOT_BEFORE}"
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
                    def before = env.KUKA_BOOT_BEFORE

                    def verifyScript =
                        '$ErrorActionPreference = "Stop"\n' +
                        '$before = [DateTime]::Parse("' + before + '").ToUniversalTime()\n' +
                        '$current = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime.ToUniversalTime()\n' +
                        'Write-Output "Previous boot: $before"\n' +
                        'Write-Output "Current boot: $current"\n' +
                        'if ($current -le $before.AddSeconds(30)) { throw "Kuka reboot was not detected!" }\n' +
                        'Write-Output "SUCCESS: Kuka reboot confirmed."\n' +
                        '$deadline = (Get-Date).AddMinutes(3)\n' +
                        '$running = $false\n' +
                        'while ((Get-Date) -lt $deadline) {\n' +
                        '  $service = Get-Service Spooler\n' +
                        '  Write-Output "Spooler status: $($service.Status)"\n' +
                        '  if ($service.Status -eq "Running") { $running = $true; break }\n' +
                        '  Start-Sleep -Seconds 5\n' +
                        '}\n' +
                        'if (-not $running) { throw "Spooler did not start after reboot!" }\n' +
                        'Write-Output "SUCCESS: Spooler is running after reboot."\n'

                    def result = remotePs(
                        env.KUKA_HOST,
                        env.KUKA_USER,
                        verifyScript
                    )

                    echo result
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All Kuka operations completed successfully!'
        }

        failure {
            echo 'FAILED: One or more operations failed. Check Console Output.'
        }

        always {
            echo 'Kuka maintenance pipeline finished.'
        }
    }
}

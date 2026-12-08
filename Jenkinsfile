pipeline {
    agent any
    options { timestamps(); skipStagesAfterUnstable() }
    environment {
        MAVEN_OPTS = '-Xmx192m'
        NEXUS_URL = 'http://nexus:8081/repository/maven-snapshots/'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Test') {
            steps { sh 'chmod +x mvnw; ./mvnw -B clean test -DargLine=-Xmx192m' }
        }
        stage('Package JAR') {
            steps { sh './mvnw -B package -DskipTests' }
        }
        stage('Archive JAR') {
            steps { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
        }
        stage('Publish to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASSWORD')]) {
                    sh '''
                        set +x
                        umask 077
                        settings=$(mktemp)
                        trap 'rm -f "$settings"' EXIT
                        cat > "$settings" <<'SETTINGS'
<settings><servers><server>
<id>nexus-snapshots</id>
<username>${env.NEXUS_USER}</username>
<password>${env.NEXUS_PASSWORD}</password>
</server></servers></settings>
SETTINGS
                        ./mvnw -B -s "$settings" deploy -DskipTests
                    '''
                }
            }
        }
    }
    post {
        always { junit 'target/surefire-reports/*.xml' }
        success { echo 'Tests, JAR packaging, archiving and Nexus upload succeeded.' }
    }
}

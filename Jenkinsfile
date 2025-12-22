pipeline {
  agent any

  tools {
    maven 'Maven-3.6.2'
    jdk   'OpenJDK8'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    skipDefaultCheckout()
  }

  environment {
    MAVEN_SETTINGS_FILE_ID = 'artifactory-maven-settings'

    // Artifactory URLs (container DNS "artifactory" as in your logs)
    ARTIFACTORY_BASE_URL   = 'http://artifactory:8081/artifactory'
    ARTIFACTORY_RELEASE_REPO  = 'libs-release-local'
    ARTIFACTORY_SNAPSHOT_REPO = 'libs-snapshot-local'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Feature: Build & Unit Tests') {
      when { branch 'feature/*' }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            sh '''
              set -euo pipefail
              echo "=== Feature branch: build & unit tests ==="
              mvn -s "${MAVEN_SETTINGS}" -U clean package
            '''
          }
        }
      }
    }

    stage('Feature: Integration Tests (#test-all)') {
      when {
        allOf {
          branch 'feature/*'
          expression {
            return sh(
              script: "git log -1 --pretty=%B | grep -q '#test-all'",
              returnStatus: true
            ) == 0
          }
        }
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            script {
              echo "===   Feature branch: integration tests requested (#test-all) ==="
              checkoutTestingSuiteFile('tests-sanity.txt')
              runSimulatorWithTelemetryAndAnalytics(env.MAVEN_SETTINGS, '99-SNAPSHOT')
            }
          }
        }
      }
    }

    stage('Main: Build, Integration & Publish') {
      when { anyOf { branch 'master'; branch 'main' } }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            script {
              echo "=== Main branch: build + integration tests + publish ==="
              checkoutTestingSuiteFile('tests-sanity.txt')
              runSimulatorWithTelemetryAndAnalytics(env.MAVEN_SETTINGS, '99-SNAPSHOT')

              echo "=== Main branch: publish analytics to Artifactory (skip tests) ==="
              sh '''
                set -euo pipefail
                mvn -s "${MAVEN_SETTINGS}" -U deploy -DskipTests
              '''
            }
          }
        }
      }
    }

    stage('Release: Build & Publish') {
      when { branch 'release/*' }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          ),
          usernamePassword(
            credentialsId: 'gitlab-https',
            usernameVariable: 'GIT_USERNAME',
            passwordVariable: 'GIT_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            script {
              echo "=== Release branch: calculate version, set, build, deploy (release repo) ==="

              def releaseVersion = determineNextVersion()

              // Pick a server id that actually exists in the managed settings.xml
              // Prefer: releases -> central -> snapshots (last resort)
              def deployServerId = pickExistingServerId(env.MAVEN_SETTINGS, ['releases', 'central', 'snapshots'])

              def releaseRepoUrl = "${env.ARTIFACTORY_BASE_URL}/${env.ARTIFACTORY_RELEASE_REPO}"
              def altRepo = "${deployServerId}::default::${releaseRepoUrl}"

              sh """
                set -euo pipefail
                echo "Release version: ${releaseVersion}"
                echo "Using serverId for deploy: ${deployServerId}"
                echo "Deploy URL: ${releaseRepoUrl}"

                mvn -s "${env.MAVEN_SETTINGS}" -U versions:set -DnewVersion=${releaseVersion}
                mvn -s "${env.MAVEN_SETTINGS}" -U versions:commit

                mvn -s "${env.MAVEN_SETTINGS}" -U clean package

                # Critical fix: force deploy to a repo using a serverId that exists in settings.xml
                mvn -s "${env.MAVEN_SETTINGS}" -U deploy -DskipTests -DaltDeploymentRepository=${altRepo}
              """

              // Tag and push tag
              tagAndPush(
                releaseVersion,
                "https://${env.GIT_USERNAME}:${env.GIT_PASSWORD}@gitlab.com/tziyon31/analytics.git"
              )
            }
          }
        }
      }
    }

  }
}

/* ================= FUNCTIONS (below pipeline) ================= */

def determineNextVersion() {
  def branchName = (env.BRANCH_NAME ?: "").trim()
  if (!branchName.startsWith("release/")) {
    error "determineNextVersion called on non-release branch: '${branchName}'"
  }

  def baseVersion = branchName.replaceFirst(/^release\//, '').trim()

  // Accept x.y (like 1.1)
  if (!(baseVersion ==~ /^\d+\.\d+$/)) {
    error "Invalid release branch format. Expected release/x.y but got '${branchName}' (base='${baseVersion}')"
  }

  echo "Base version from branch: ${baseVersion}"

  def latestTag = sh(
    script: "git tag -l 'v${baseVersion}.*' '${baseVersion}.*' | sed 's/^v//' | sort -V | tail -1",
    returnStdout: true
  ).trim()

  int patchVersion = 0
  if (latestTag) {
    echo "Latest tag found: ${latestTag}"
    def parts = latestTag.split('\\.')
    patchVersion = (parts.length >= 3) ? (parts[2].toInteger() + 1) : 1
  } else {
    echo "No existing tags found, starting with patch 0"
    patchVersion = 0
  }

  def fullVersion = "${baseVersion}.${patchVersion}"
  echo "Calculated next full version: ${fullVersion}"
  return fullVersion
}

/**
 * Pretty helper: choose first <server><id>...</id></server> that exists inside the provided settings.xml file.
 * This prevents 401 caused by Maven using a server id that does not exist in settings.xml.
 */
def pickExistingServerId(String settingsPath, List<String> preferredIds) {
  for (String id : preferredIds) {
    def exists = sh(
      script: "grep -q \"<id>${id}</id>\" '${settingsPath}'",
      returnStatus: true
    ) == 0

    if (exists) {
      return id
    }
  }

  // If none exist, fail fast with a helpful message
  def knownIds = sh(
    script: "grep -oE '<id>[^<]+'</id>' '${settingsPath}' | sed 's/<\\/?id>//g' | tr '\\n' ' ' || true",
    returnStdout: true
  ).trim()

  error "No suitable server id found in settings.xml. Tried: ${preferredIds}. Found ids: [${knownIds}]"
}

def checkoutTestingSuiteFile(String suiteFile) {
  dir('testing-suite') {
    deleteDir()

    checkout([
      $class: 'GitSCM',
      branches: [[name: '*/master']], // change to */main if you rename it
      userRemoteConfigs: [[
        url: 'https://gitlab.com/tziyon31/testing.git',
        credentialsId: 'gitlab-https'
      ]],
      extensions: [
        [$class: 'SparseCheckoutPaths', sparseCheckoutPaths: [[path: suiteFile]]],
        [$class: 'CloneOption', shallow: true, noTags: true, depth: 1, timeout: 10]
      ]
    ])

    sh """
      set -euo pipefail
      cp -f "${suiteFile}" "${WORKSPACE}/tests.txt"
    """
  }
}

def runSimulatorWithTelemetryAndAnalytics(String mavenSettingsPath, String analyticsVersion) {
  sh """
    set -euo pipefail

    echo "=== Build analytics jar ==="
    mvn -s "${mavenSettingsPath}" clean package

    ANALYTICS_VERSION=\$(mvn -q -s "${mavenSettingsPath}" -DforceStdout help:evaluate -Dexpression=project.version)
    ANALYTICS_ARTIFACT=\$(mvn -q -s "${mavenSettingsPath}" -DforceStdout help:evaluate -Dexpression=project.artifactId)

    rm -rf deps
    mkdir -p deps

    echo "=== Pull telemetry + simulator jars from Artifactory ==="
    mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
      -Dartifact=com.lidar:telemetry:99-SNAPSHOT:jar \\
      -DoutputDirectory=deps

    mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
      -Dartifact=com.lidar:simulator:99-SNAPSHOT:jar \\
      -DoutputDirectory=deps

    ANALYTICS_JAR="target/\${ANALYTICS_ARTIFACT}-\${ANALYTICS_VERSION}.jar"
    TELEMETRY_JAR=\$(ls -1 deps/telemetry-*.jar | head -n 1)
    SIMULATOR_JAR=\$(ls -1 deps/simulator-*.jar | head -n 1)

    echo "=== Using JARs ==="
    ls -la "\${SIMULATOR_JAR}" "\${ANALYTICS_JAR}" "\${TELEMETRY_JAR}"

    echo "=== Verifying tests.txt exists (simulator requirement) ==="
    test -f "${WORKSPACE}/tests.txt"

    echo "=== Running simulator ==="
    java -cp "\${SIMULATOR_JAR}:\${ANALYTICS_JAR}:\${TELEMETRY_JAR}" com.lidar.simulation.Simulator
  """
}

def tagAndPush(String version, String remoteUrl) {
  sh """
    set -euo pipefail
    git config user.name "jenkins"
    git config user.email "jenkins@local"

    git tag -a "${version}" -m "Release ${version}"

    git remote set-url origin "${remoteUrl}"
    git push origin "${version}"
  """
}

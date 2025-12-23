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
              echo "===  Feature branch: integration tests requested (#test-all) ==="
              checkoutTestingSuiteFile('tests-sanity.txt')
              runSimulatorWithTelemetryAndAnalytics(env.MAVEN_SETTINGS, '99-SNAPSHOT')
            }
          }
        }
      }
    }

    stage('Main: Build') {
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
              echo "=== Main branch: BUILD analytics ==="
              sh '''
                set -euo pipefail
                mvn -s "${MAVEN_SETTINGS}" -U clean package
              '''
            }
          }
        }
      }
    }

    stage('Main: Integration') {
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
              echo "=== Main branch: PARALLEL integration tests (analytics) ==="

              // 1) Fetch full test suite into workspace
              checkoutTestingSuiteFile('tests-full.txt')

              // 2) Split tests-full.txt into two shards
              sh '''
                set -euo pipefail
                if [ ! -f "tests.txt" ]; then
                  echo "ERROR: tests.txt not found after checkoutTestingSuiteFile"
                  ls -la || true
                  exit 1
                fi

                mv tests.txt tests-full.txt

                echo "=== Splitting tests-full.txt into two shards ==="
                split -n l/2 tests-full.txt tests-part-
                mv tests-part-aa tests-part-1.txt
                mv tests-part-ab tests-part-2.txt
              '''

              // 3) Run two shards in parallel
              parallel(
                shard1: {
                  runSimulatorShard(env.MAVEN_SETTINGS, 'tests-part-1.txt', 'shard1')
                },
                shard2: {
                  runSimulatorShard(env.MAVEN_SETTINGS, 'tests-part-2.txt', 'shard2')
                }
              )
            }
          }
        }
      }
    }

    stage('Main: Publish') {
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
              echo "=== Main branch: PUBLISH analytics to Artifactory (skip tests) ==="
              sh '''
                set -euo pipefail
                mvn -s "${MAVEN_SETTINGS}" -U deploy -DskipTests
              '''
            }
          }
        }
      }
    }

    stage('Release: Prepare & Build') {
      when { branch 'release/*' }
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
              echo "=== Release branch: calculate base & full version, set, build ==="

              def baseVersion = getReleaseBaseVersion()
              def releaseVersion = determineNextVersion()

              sh """
                set -euo pipefail
                echo "Base version: ${baseVersion}"
                echo "Release version: ${releaseVersion}"

                echo "Setting Maven version to ${releaseVersion}"
                mvn -s "${env.MAVEN_SETTINGS}" -U versions:set -DnewVersion=${releaseVersion}
                mvn -s "${env.MAVEN_SETTINGS}" -U versions:commit
                
                echo "Updating com.lidar dependency properties to ${releaseVersion}"
                mvn -s "${env.MAVEN_SETTINGS}" -U versions:set-property -Dproperty=lidar.telemetry.version -DnewVersion=${releaseVersion}
                mvn -s "${env.MAVEN_SETTINGS}" -U versions:commit

                mvn -s "${env.MAVEN_SETTINGS}" -U clean package
              """

              env.BASE_VERSION = baseVersion
              env.RELEASE_VERSION = releaseVersion
            }
          }
        }
      }
    }

    stage('Release: Validate Versions & Integration') {
      when { branch 'release/*' }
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
              echo "=== Release branch: validate com.lidar versions + run integration tests ==="

              def baseVersion = env.BASE_VERSION ?: getReleaseBaseVersion()

              validateAnalyticsComLidarVersions(baseVersion, env.MAVEN_SETTINGS)

              checkoutTestingSuiteFile('tests-full.txt')
              runAnalyticsReleaseIntegrationTests(baseVersion, env.MAVEN_SETTINGS)
            }
          }
        }
      }
    }

    stage('Release: Publish & Tag') {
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
              echo "=== Release branch: deploy (release repo) + tag ==="

              def releaseVersion = env.RELEASE_VERSION ?: determineNextVersion()

              // Pick a server id that actually exists in the managed settings.xml
              // Prefer: releases -> central -> snapshots (last resort)
              def deployServerId = pickExistingServerId(env.MAVEN_SETTINGS, ['releases', 'central', 'snapshots'])

              def releaseRepoUrl = "${env.ARTIFACTORY_BASE_URL}/${env.ARTIFACTORY_RELEASE_REPO}"
              def altRepo = "${deployServerId}::default::${releaseRepoUrl}"

              sh """
                set -euo pipefail
                echo "Release version (publish): ${releaseVersion}"
                echo "Using serverId for deploy: ${deployServerId}"
                echo "Deploy URL: ${releaseRepoUrl}"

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

// Extract base version x.y from release/x.y (same pattern as product)
def getReleaseBaseVersion() {
  def branchName = env.BRANCH_NAME ?: ""
  if (!branchName.startsWith("release/")) {
    error "getReleaseBaseVersion called on non-release branch: ${branchName}"
  }

  def baseVersion = branchName.replaceFirst(/^release\//, '')
  if (!(baseVersion ==~ /^[0-9]+\.[0-9]+$/)) {
    error "Invalid release branch format. Expected release/x.y but got: ${branchName}"
  }
  return baseVersion
}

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
  // Kept for backward compatibility in feature/release flows that still call it.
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

// Parallel shard runner for analytics main integration
def runSimulatorShard(String mavenSettingsPath, String testsFile, String shardName) {
  dir("it-${shardName}") {
    sh """
      set -euo pipefail

      echo "=== [${shardName}] Preparing tests from ${testsFile} ==="
      cp -f "../${testsFile}" tests.txt
      test -f "tests.txt"

      ANALYTICS_VERSION=\$(mvn -q -s "${mavenSettingsPath}" -f .. -DforceStdout help:evaluate -Dexpression=project.version)
      ANALYTICS_ARTIFACT=\$(mvn -q -s "${mavenSettingsPath}" -f .. -DforceStdout help:evaluate -Dexpression=project.artifactId)
      ANALYTICS_JAR="../target/\${ANALYTICS_ARTIFACT}-\${ANALYTICS_VERSION}.jar"
      if [ ! -f "\${ANALYTICS_JAR}" ]; then
        echo "ERROR: Analytics JAR not found: \${ANALYTICS_JAR}"
        ls -la ../target || true
        exit 1
      fi

      rm -rf deps
      mkdir -p deps

      echo "=== [${shardName}] Downloading telemetry and simulator from Artifactory ==="
      mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
        -Dartifact=com.lidar:telemetry:99-SNAPSHOT:jar \\
        -DoutputDirectory=deps
      mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
        -Dartifact=com.lidar:simulator:99-SNAPSHOT:jar \\
        -DoutputDirectory=deps

      TELEMETRY_JAR=\$(ls -1 deps/telemetry-*.jar | head -n 1)
      SIMULATOR_JAR=\$(ls -1 deps/simulator-*.jar | head -n 1)
      if [ -z "\${TELEMETRY_JAR}" ] || [ -z "\${SIMULATOR_JAR}" ]; then
        echo "ERROR: Could not find telemetry or simulator JARs"
        ls -la deps || true
        exit 1
      fi

      echo "=== [${shardName}] Running simulator ==="
      java -cp "\${SIMULATOR_JAR}:\${ANALYTICS_JAR}:\${TELEMETRY_JAR}" com.lidar.simulation.Simulator
    """
  }
}

// Analytics-specific validation:
// - analytics depends on telemetry, so we validate telemetry version is not SNAPSHOT and matches base version
def validateAnalyticsComLidarVersions(String baseVersion, String mavenSettingsPath) {
  withEnv(["BASE_VERSION=${baseVersion}", "MVN_SETTINGS=${mavenSettingsPath}"]) {
    sh '''
      set -euo pipefail

      echo "=== Validating com.lidar versions for analytics release BASE_VERSION=${BASE_VERSION} ==="

      # 1) Hard fail if repo files explicitly reference SNAPSHOT for com.lidar (pom is the common place)
      # Only check XML and properties files, exclude Jenkinsfile and other non-dependency files
      if grep -RIn --exclude-dir=target --exclude-dir=.git --include="*.xml" --include="*.properties" "com\\.lidar" . | grep -E "SNAPSHOT" >/dev/null 2>&1; then
        echo "ERROR: Found SNAPSHOT reference for com.lidar in repository files:"
        grep -RIn --exclude-dir=target --exclude-dir=.git --include="*.xml" --include="*.properties" "com\\.lidar" . | grep -E "SNAPSHOT" || true
        exit 1
      fi

      # 2) Evaluate common version properties (if they exist) and enforce: not SNAPSHOT + same major.minor
      # If a property doesn't exist, mvn will print an error; we treat missing as "skip".
      eval_prop () {
        local expr="$1"
        mvn -s "$MVN_SETTINGS" -q -DforceStdout -Dexpression="$expr" help:evaluate 2>/dev/null || true
      }

      TELEMETRY_VER="$(eval_prop lidar.telemetry.version | tr -d '\\r' | tail -1 | xargs || true)"

      check_ver () {
        local name="$1"
        local ver="$2"
        if [ -z "$ver" ]; then
          echo "Info: $name not defined (skipping property check)."
          return 0
        fi
        if echo "$ver" | grep -qi "SNAPSHOT"; then
          echo "ERROR: $name is SNAPSHOT: $ver"
          exit 1
        fi
        if ! echo "$ver" | grep -Eq "^${BASE_VERSION}\\.[0-9]+$"; then
          echo "ERROR: $name not compatible with ${BASE_VERSION}.x : $ver"
          exit 1
        fi
        echo "OK: $name=$ver"
      }

      check_ver "lidar.telemetry.version" "$TELEMETRY_VER"

      echo "Dependency/version validation PASSED."
    '''
  }
}

// Run parallel integration tests for analytics release
def runAnalyticsReleaseIntegrationTests(String baseVersion, String mavenSettingsPath) {
  // 1) Fetch full test suite into workspace
  checkoutTestingSuiteFile('tests-full.txt')

  // 2) Split tests-full.txt into two shards
  sh '''
    set -euo pipefail
    if [ ! -f "tests.txt" ]; then
      echo "ERROR: tests.txt not found after checkoutTestingSuiteFile"
      ls -la || true
      exit 1
    fi

    mv tests.txt tests-full.txt

    echo "=== Splitting tests-full.txt into two shards ==="
    split -n l/2 tests-full.txt tests-part-
    mv tests-part-aa tests-part-1.txt
    mv tests-part-ab tests-part-2.txt
  '''

  // 3) Run two shards in parallel
  parallel(
    shard1: {
      runSimulatorShard(mavenSettingsPath, 'tests-part-1.txt', 'rel-shard1')
    },
    shard2: {
      runSimulatorShard(mavenSettingsPath, 'tests-part-2.txt', 'rel-shard2')
    }
  )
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

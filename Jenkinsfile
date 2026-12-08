
@Library('slovink-terratest@v2') _

terratestPipeline(
    testProject               : 'pinnacles-data-center',

    unitCredentialsId         : 'gcp-platform-ops',
    integrationCredentialsId  : 'gcp-platform-ops',

    integrationTimeoutMin     : 90,
    lockLabel                 : 'gcp-terratest-slot',

    podTemplate               : 'terratest',
    slackChannel              : '#infra-ci',

    e2eJob                    : 'slovink/terraform-google-e2e/main'
)

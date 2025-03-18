react-frontend:

pool:
  name: CRAgentPool
#Your build pipeline references an undefined variable named ‘pat’. Create or edit the build pipeline for this YAML file, define the variable on the Variables tab. See https://go.microsoft.com/fwlink/?linkid=865972

steps:
- task: NodeTool@0
  displayName: 'Use Node 18.x'
  inputs:
    versionSpec: 18.x

- powershell: |
   npm install
   
   npm run build
   
   
   
  displayName: 'build Script'

- powershell: |
   
   $env:GIT_ASKPASS = "echo"
   
   git clone https://$(pat)@dev.azure.com/sanasyed1998786/MicroservicesAI/_git/CodeReviewAIWeb
   
   
   Remove-Item -Recurse -Force CodeReviewAIWeb/wwwroot/react/*
   
   
   Copy-Item -Path "../CodeReviewAI/wwwroot/react/*" -Destination "CodeReviewAIWeb/wwwroot/react/" -Recurse
   
   
   cd CodeReviewAIWeb
   git config user.email "$(Build.RequestedForEmail)"
   git config user.name "$(Build.RequestedFor)"
   git add .
   git commit -m "Updated React Build from Azure DevOps Pipeline"
   git push origin master
   
  displayName: 'PowerShell Script'

- task: PublishPipelineArtifact@1
  displayName: 'Publish Pipeline Artifact'
  inputs:
    artifact: react


MVC:
pool:
  name: self-hosted
#Your build pipeline references the ‘BuildConfiguration’ variable, which you’ve selected to be settable at queue time. Create or edit the build pipeline for this YAML file, define the variable on the Variables tab, and then select the option to make it settable at queue time. See https://go.microsoft.com/fwlink/?linkid=865971
#Your build pipeline references the ‘BuildConfiguration’ variable, which you’ve selected to be settable at queue time. Create or edit the build pipeline for this YAML file, define the variable on the Variables tab, and then select the option to make it settable at queue time. See https://go.microsoft.com/fwlink/?linkid=865971
variables:
  RestoreBuildProjects: '**/*.csproj'

steps:
- task: DotNetCoreCLI@2
  displayName: Restore
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    command: restore
    projects: '$(Parameters.RestoreBuildProjects)'

- task: DotNetCoreCLI@2
  displayName: Build
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    projects: '$(Parameters.RestoreBuildProjects)'
    arguments: '--configuration $(BuildConfiguration)'

- task: DotNetCoreCLI@2
  displayName: Publish
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    command: publish
    publishWebProjects: false
    projects: '$(Parameters.RestoreBuildProjects)'
    arguments: '--configuration $(BuildConfiguration) --output $(build.artifactstagingdirectory)'
    zipAfterPublish: false

- task: PublishBuildArtifacts@1
  displayName: 'Publish Artifact'
  inputs:
    PathtoPublish: '$(build.artifactstagingdirectory)'
  condition: succeededOrFailed()

web api:
pool:
  name: self-hosted
#Your build pipeline references the ‘BuildConfiguration’ variable, which you’ve selected to be settable at queue time. Create or edit the build pipeline for this YAML file, define the variable on the Variables tab, and then select the option to make it settable at queue time. See https://go.microsoft.com/fwlink/?linkid=865971
#Your build pipeline references the ‘BuildConfiguration’ variable, which you’ve selected to be settable at queue time. Create or edit the build pipeline for this YAML file, define the variable on the Variables tab, and then select the option to make it settable at queue time. See https://go.microsoft.com/fwlink/?linkid=865971
variables:
  RestoreBuildProjects: '**/*.csproj'

steps:
- task: DotNetCoreCLI@2
  displayName: Restore
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    command: restore
    projects: '$(Parameters.RestoreBuildProjects)'
    vstsFeed: '2bc95928-c0b2-4681-b4d1-1b5cfa0a261b/523a1dd3-d4b1-44a6-8311-7da15e04969a'

- task: DotNetCoreCLI@2
  displayName: Build
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    projects: '$(Parameters.RestoreBuildProjects)'
    arguments: '--configuration $(BuildConfiguration)'

- task: DotNetCoreCLI@2
  displayName: Publish
  inputs:
    azureSubscription: 'Free Trial (2d00bd8e-67d1-43ae-9df2-cf9be20447e0)'
    command: publish
    publishWebProjects: false
    projects: '$(Parameters.RestoreBuildProjects)'
    arguments: '--configuration $(BuildConfiguration) --output $(build.artifactstagingdirectory)'
    zipAfterPublish: false

- task: PublishBuildArtifacts@1
  displayName: 'Publish Artifact'
  inputs:
    PathtoPublish: '$(build.artifactstagingdirectory)'
  condition: succeededOrFailed()

Replace variables :
steps:
- task: SETISAS.replace-variables-in-file.custom-build-release-task.replace-variables-in-file@1
  displayName: 'Replace variables'
  inputs:
    filepath: '$(System.DefaultWorkingDirectory)/_CRAuthConfig-API''s/drop/s/appsettings.json'

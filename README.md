
name: UE5 Build & Automated Tests

on:
  push:
    branches: [ "main", "develop" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-and-test:
    # Utilise un runner auto-hébergé (self-hosted) qui dispose d'UE5 et du label 'ue5'
    runs-on: [self-hosted, windows, ue5]

    env:
      UE_ROOT: "C:\\Program Files\\Epic Games\\UE_5.4"
      PROJECT_PATH: "${{ github.workspace }}\\MyGame\\MyGame.uproject"
      REPORT_DIR: "${{ github.workspace }}\\TestResults"

    steps:
      - name: Checkout repository (with LFS)
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Compile Editor & Project
        shell: pwsh
        run: |
          & "$env:UE_ROOT\Engine\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.exe" `
            MyGameEditor Win64 Development `
            -Project="$env:PROJECT_PATH" `
            -WaitMutex -FromMsBuild

      - name: Run Unreal Automation Tests (Gauntlet / Functional / Unit)
        shell: pwsh
        run: |
          New-Item -ItemType Directory -Force -Path $env:REPORT_DIR | Out-Null
          & "$env:UE_ROOT\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" `
            "$env:PROJECT_PATH" `
            -ExecCmds="Automation RunTests Project; Quit" `
            -TestExit="Automation Test Queue Empty" `
            -ReportOutputPath="$env:REPORT_DIR" `
            -NullRHI -unattended -nopause -nosplash

      - name: Upload Test Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ue5-test-reports
          path: TestResults/**

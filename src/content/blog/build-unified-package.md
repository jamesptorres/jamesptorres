---
title: "Do You Git It? Part 2: Building a unified package in Azure DevOps"
description: "Automate building your D365 F&O code into a Power Platform unified package with an Azure DevOps pipeline: the foundation for gated check-ins and automated deployments."
pubDate: 2026-11-30
tags: ["D365 F&O", "Technical"]
heroImage: ./images/build-unified-package/part2-cover.png
heroAlt: "Do You Git It? Part 2: Building a unified package in Azure DevOps, with a diagram of commits moving between test and main branches"
draft: false
---

In [Part 1](/blog/tfvc-to-git-step-by-step/), we moved the code from TFVC into Git, with a `Metadata` and a `Projects` folder and `main` and `test` branches. The next step is to stop preparing code packages by hand.

Once a pipeline builds the package, two things become possible. Every change can be built and checked automatically before it's merged, which is a gated check-in. And every deployment can start from the same, repeatable package, instead of whatever was built on someone's machine. I'll cover both later in the series.

Part 2 lays the foundation: an Azure DevOps pipeline that compiles your X++ code into a package a unified environment will accept, and a quick way to check that package before you trust it. Deploying it comes in Part 3.

> **Tested on:** D365 F&O 10.0.49 (application build 10.0.2790.83, platform build 7.0.8199.55), in November 2026, with five ISV packages as the test case. Values you supply are shown in angle brackets, like `<org>`.

## Why you need a pipeline

A unified sandbox or production environment only accepts compiled code as a **Power Platform unified package**, and a pipeline is Microsoft's supported way to build one. The shortcuts don't work:

- **Visual Studio deploys only to a unified developer environment (UDE).** It can't push code to a sandbox or production.
- **Create Deployment Package in Visual Studio isn't a route.** Microsoft says packages can't be created from Visual Studio in the unified experience. In our tests the button ran, but the package it produced had no compiled code in it.
- **ModelUtil.exe only converts.** It turns an existing legacy package into a unified package. It doesn't build one from source.
- **A sandbox can't give you build tools.** Visual Studio downloads what it needs to build only when it's connected to a UDE.

## Before you start

You'll need:

- **An existing X++ repo** in Azure Repos Git, with `main` and `test` branches. See [Part 1](/blog/tfvc-to-git-step-by-step/) for how to set one up.
- **Visual Studio** with the F&O tools and **Power Platform Tools**, connected to a UDE, with the repo cloned (Steps 2, 3, and 5).
- **Rights in Azure DevOps** to install organization extensions, create an Artifacts feed, and create a pipeline (Steps 4, 6, and 9).
- **A personal access token** with the **Packaging: Read & write** scope (Step 6).

Two limits are worth knowing up front. Check the current figures, since they change:

- **Azure Artifacts storage:** a free organization gets 2 GiB. The five build packages take a little over 1 GiB, so one release fits, but two won't.
- **Microsoft-hosted agents:** a free organization gets a monthly allowance of minutes, and each job can run for 60 minutes at most. A build fits comfortably. The limit matters in Part 3.

### What gets added to the repo

Part 1's layout doesn't change. The pipeline adds one file and two folders:

```text
C:\Repos\<RepoName>
├── azure-pipelines.yml        new: the pipeline definition
├── Pipelines/                 new
│   ├── nuget.config           points at the Artifacts feed
│   └── packages.config        pins the build package versions
├── Metadata/                  from Part 1, unchanged
├── Projects/
│   ├── YourProject/           from Part 1, unchanged
│   └── BuildProject/          new: the solution the pipeline builds
├── .gitignore                 from Part 1, unchanged
└── README.md
```

These files travel through the same branch flow as any other change. Add them on a feature branch off `test`, such as `feature/build-pipeline`, and merge into `test` with a pull request.

## Step 1: Record the target environment's versions and URL

You need three values from the environment you'll deploy to. The build numbers decide which build packages you can use in Step 5.

- **Application build** and **platform build:** in F&O, open **Settings** (the gear icon) **> About**.
- **Environment URL:** in the Power Platform admin center, open **Manage > Environments**, then select your environment. Use the **Environment URL** (`https://<name>.crm.dynamics.com`), not the Finance and Operations URL. Deployments target the Environment URL.

![Power Platform admin center, Manage > Environments > environment details, with the Environment URL highlighted and the Finance and Operations URL marked as not the one to use](./images/build-unified-package/01-ppac-environment-url.png)

> **Write down the full build numbers.** The release name alone, such as 10.0.49, isn't enough. Quality updates change the last part of the build number, and Step 5 compares against the full number.

## Step 2: Create the build solution

The pipeline builds a Visual Studio solution, so the repo needs one solution with one X++ project per package. Microsoft's rules are simple:

- **One project per package** you want in the deployment: your own packages, and any ISV packages you hold as source.
- **The project can be empty.** A package is always built in full, so the project doesn't need any objects in it.
- **One project covers a package with several models.** Point it at any one of them.
- **The solution sets the build order.**

In Visual Studio, on your feature branch:

1. Select **File > New > Project** and choose the **Finance Operations** template.
2. Name the project after the package, such as `Build_<PackageName>`, set **Location** to `<repo>\Projects`, name the solution `BuildProject`, and leave **Place solution and project in the same directory** unticked.
3. Open the project's **Properties**, set **Model** to a model in that package, and select **OK**.

![Visual Studio project Properties with the Model set, and Solution Explorer showing the BuildProject solution with one project per package](./images/build-unified-package/02-project-properties.png)

4. For each other package, right-click the solution, select **Add > New Project**, and repeat steps 2 and 3.
5. Right-click the solution and select **Properties > Project Dependencies**. For each project, tick the projects whose packages it references.

![The solution's Project Dependencies page, with one project selected and the projects it depends on ticked](./images/build-unified-package/03-project-dependencies.png)

6. On the **Build Order** tab, check that base packages come before the packages that depend on them.
7. Select **File > Save All**, then build the solution once to confirm it compiles.

## Step 3: Make sure the build has everything it needs in Git

A Microsoft-hosted agent starts from a clean clone. Anything the build needs that isn't in Git will be missing, even though it builds fine on your machine.

For each package, these must be tracked:

- the package's `Descriptor` folder
- the model source folders
- any .NET DLL the X++ code references that the build doesn't produce itself. This is common with ISV packages.

Compiled output, `XppMetadata`, `.xref` files, and build logs must not be. Part 1's `.gitignore` already excludes them.

The DLLs are the tricky part, because Part 1's `.gitignore` ignores every `*.dll` and every `bin/` folder. To find the ones you need:

1. Check the vendor's documentation first. Many ISVs list the files that belong in source control.
2. Otherwise, look in the package's `bin` folder on a machine where the model was imported but not yet built. DLLs already there shipped with the model.
3. Ignore anything named `Dynamics.AX.<PackageName>.*`. That's compiled output.

Then re-include just those files at the end of `.gitignore`, one block per package. The order of the lines matters:

```gitignore
!Metadata/<PackageName>/bin/
Metadata/<PackageName>/bin/*
!Metadata/<PackageName>/bin/<DllName>.dll
```

Check the result:

```powershell
git add -A
git ls-files "*.dll"
```

The list should show only the DLLs you meant to track. In our run, the ISV's guide named two DLLs in one package, and the other four packages needed none.

## Step 4: Install the two Azure DevOps extensions

The pipeline uses tasks from two free Marketplace extensions:

| Extension | What the pipeline uses it for |
|---|---|
| Dynamics 365 Finance and Operations Tools | Creating the unified package |
| Power Platform Build Tools | Deploying it, in Part 3 |

1. In Azure DevOps, select the Azure DevOps icon at the top left, then **Organization settings** at the bottom left.
2. Select **Extensions**.

> **Already installed?** If both extensions are listed under **Installed**, skip the rest of this step.

3. Select **Browse marketplace**, search for **Dynamics 365 Finance and Operations Tools**, select **Get it free**, choose your organization, and select **Install**.
4. Repeat for **Power Platform Build Tools**.

![Azure DevOps Organization settings > Extensions > Installed, with Dynamics 365 Finance and Operations Tools and Power Platform Build Tools highlighted](./images/build-unified-package/04-extensions-installed.png)

If you don't have rights to install, the same page lets you send a request to an organization administrator.

## Step 5: Get the Microsoft build NuGet packages

A Microsoft-hosted agent has no F&O installed, so the X++ compiler and Microsoft's reference code come from five NuGet packages. Picking the right version is the part people get wrong.

**Before you start:** make sure Visual Studio is up to date, including the **Power Platform Tools** extension for Visual Studio 2022.

1. Open Visual Studio.
2. Connect to a UDE. Any version works, because you choose the release in the download dialog.
3. Select **Tools > Download Dynamics 365 FinOps NuGets for CI/CD**.

   > **Don't see it on the Tools menu?** Turn it on first: select **Tools > Options > Power Platform Tools**, tick **Download Dynamics 365 FinOps NuGets for CI/CD**, and select **OK**.

4. In **Download Packages**, pick the **Release** and the **Build**. The platform build fills in automatically.
5. Tick **Select specific NuGet packages**, and make sure all five are ticked.
6. Set **Download Location** to a short folder, then select **Download**.

![Visual Studio Tools menu and the Download Packages dialog, with the release, build, the five NuGet packages ticked, the download location, and the Download button numbered in order](./images/build-unified-package/07-vs-download-nugets.png)

> **If it doesn't work:** if the menu item is missing or the download fails, fall back to the LCS Shared asset library. The packages can also be downloaded with PowerShell, which I'll cover in a separate post.

The five packages follow two version numbers:

- **Platform build (7.0.x):** Compiler Tools and Platform Build Reference.
- **Application build (10.0.x):** Application 1, Application 2, and ApplicationSuite Build Reference.

### Version rules

1. **Same as or lower than the target environment.** Compare the full build numbers from Step 1, not just the release name.
2. **Not lower than any ISV minimum.** If an ISV states a minimum F&O version, the packages must meet it.
3. **One release for all five.** The two platform packages share one version, and the three application packages share another.
4. **Several target environments?** Use the lowest version among them. Code compiled on an older version generally runs on newer ones.

## Step 6: Create the Azure Artifacts feed and push the packages

The pipeline restores the five packages from an Azure Artifacts feed in your project, so they need to be uploaded there once per F&O release.

### Create the feed

1. In Azure DevOps, open **Artifacts** and select **Create Feed**.
2. Name it after the release and application build it holds, such as `10.0.49-10.0.2790.83`.
3. Leave **Visibility** at its default, set **Scope** to your project, and select **Create**.

![Azure DevOps Artifacts with the Create new feed panel open: the feed name, visibility, and project scope](./images/build-unified-package/05-create-feed-v2.png)

> **One feed per release.** Naming each feed after its release keeps releases cleanly separated, and you always know what's inside. The trade-off: when you move to a new F&O release, you create a new feed, and the URL in `nuget.config` changes with it.

4. Select **Connect to Feed**, then **NuGet.exe**, and copy the feed URL from the sample `nuget.config`. It looks like `https://pkgs.dev.azure.com/<org>/<project>/_packaging/<feed>/nuget/v3/index.json`.

![Connect to feed with NuGet.exe selected, and the feed URL to copy highlighted in the nuget.config sample](./images/build-unified-package/06-connect-to-feed-v2.png)

You can ignore the **Get the tools** banner. The script below signs in with a token instead.

### Push the packages

> **You'll need a personal access token** with the **Packaging: Read & write** scope. See [Create an Azure DevOps personal access token](/guides/azure-devops-personal-access-token/).

Set the three values at the top, then run this in PowerShell. It gets a current `nuget.exe`, asks for your token without showing it, pushes the five packages, and removes the saved token when it's done.

<div class="code-preview">

```powershell
# Your values
$feed   = "https://pkgs.dev.azure.com/<org>/<project>/_packaging/<feed>/nuget/v3/index.json"
$folder = "<the download location from Step 5>"
$nuget  = "C:\temp\nuget-latest\nuget.exe"

# Get a current nuget.exe
New-Item -ItemType Directory (Split-Path $nuget) -Force | Out-Null
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'
Invoke-WebRequest "https://dist.nuget.org/win-x86-commandline/latest/nuget.exe" -OutFile $nuget

# Sign in to the feed with your token
$sec = Read-Host "Paste your Azure DevOps token" -AsSecureString
$pat = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec))
& $nuget sources remove -Name "FinOpsBuild" 2>$null | Out-Null
& $nuget sources add -Name "FinOpsBuild" -Source $feed -Username "AzureDevOps" -Password $pat
Remove-Variable pat, sec

# Push the five build packages
Get-ChildItem $folder -Filter "Microsoft.Dynamics.AX.*.nupkg" -Recurse |
    Where-Object { $_.Name -notlike "Microsoft.Dynamics.AX.Application.DevALM*" } |
    ForEach-Object {
        "Pushing $($_.Name) ..."
        & $nuget push $_.FullName -Source "FinOpsBuild" -ApiKey az -Timeout 3600 -SkipDuplicate
    }

# Remove the saved token from this PC
& $nuget sources remove -Name "FinOpsBuild"
```

</div>

- **The files are large,** from about 50 MB to about 450 MB each, so each push can take several minutes.
- **`-ApiKey` can be any text.** Azure Artifacts ignores it, but NuGet requires it.
- **When you're done,** revoke the token in Azure DevOps.

Open the feed and check that all five packages are listed, with the versions you chose.

> **Out of space?** If a push fails with `402 (Payment Required ... max quantity has been exceeded)`, the organization's free Artifacts storage is full. Either set up billing under **Organization settings > Billing**, or delete packages you no longer need and empty the feed's Recycle Bin. Storage figures can take 24 to 48 hours to refresh after deleting.

## Step 7: Add nuget.config and packages.config

Two small files in the `Pipelines` folder tell the build where the packages are and which versions to restore.

`Pipelines/nuget.config`, with your feed URL from Step 6. The key is only a label:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="FinOpsBuild" value="https://pkgs.dev.azure.com/<org>/<project>/_packaging/<feed>/nuget/v3/index.json" />
  </packageSources>
</configuration>
```

`Pipelines/packages.config`, with the versions from Step 5:

```xml
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="Microsoft.Dynamics.AX.Platform.CompilerPackage" version="7.0.8199.55" targetFramework="net40" />
  <package id="Microsoft.Dynamics.AX.Platform.DevALM.BuildXpp" version="7.0.8199.55" targetFramework="net40" />
  <package id="Microsoft.Dynamics.AX.Application1.DevALM.BuildXpp" version="10.0.2790.83" targetFramework="net40" />
  <package id="Microsoft.Dynamics.AX.Application2.DevALM.BuildXpp" version="10.0.2790.83" targetFramework="net40" />
  <package id="Microsoft.Dynamics.AX.ApplicationSuite.DevALM.BuildXpp" version="10.0.2790.83" targetFramework="net40" />
</packages>
```

- **Keep both out of the repo root.** A `nuget.config` in the root can change how Visual Studio restores packages for other projects in the repo.
- **The versions live in three places:** `packages.config`, and the `PlatformVersion` and `ApplicationVersion` variables in the pipeline. They must always match exactly.

## Step 8: Add the pipeline YAML

Add `azure-pipelines.yml` to the repo root. This version builds and packages only. Part 3 adds the deploy stage.

<div class="code-preview">

```yaml
# Builds the X++ models into a Power Platform unified package.
# Part 3 adds a stage that deploys it.

trigger: none   # run manually

variables:
  # Build package versions (must match Pipelines/packages.config)
  PlatformVersion: '7.0.8199.55'      # Compiler Tools, Platform Build Reference
  ApplicationVersion: '10.0.2790.83'  # Application 1, Application 2, ApplicationSuite

  # Repo paths
  MetadataPath: '$(Build.SourcesDirectory)/Metadata'
  SolutionPath: '$(Build.SourcesDirectory)/Projects/BuildProject/BuildProject.sln'
  NuGetConfigPath: '$(Build.SourcesDirectory)/Pipelines'

  # Working paths (no need to change)
  NuGetInstallDir: '$(Build.SourcesDirectory)/NuGets'
  CompilerPackage: '$(NuGetInstallDir)/Microsoft.Dynamics.AX.Platform.CompilerPackage'
  PlatformBuildRef: '$(NuGetInstallDir)/Microsoft.Dynamics.AX.Platform.DevALM.BuildXpp'
  App1BuildRef: '$(NuGetInstallDir)/Microsoft.Dynamics.AX.Application1.DevALM.BuildXpp'
  App2BuildRef: '$(NuGetInstallDir)/Microsoft.Dynamics.AX.Application2.DevALM.BuildXpp'
  AppSuiteBuildRef: '$(NuGetInstallDir)/Microsoft.Dynamics.AX.ApplicationSuite.DevALM.BuildXpp'
  UnifiedPackageOutput: '$(Build.ArtifactStagingDirectory)/UnifiedPackage'

stages:
  - stage: Build
    displayName: 'Build and package'
    jobs:
      - job: BuildXpp
        displayName: 'Compile X++ and create unified package'
        pool:
          vmImage: 'windows-latest'
        timeoutInMinutes: 120
        steps:
          - task: NuGetCommand@2
            displayName: 'Restore Microsoft build packages'
            inputs:
              command: 'custom'
              arguments: >
                install "$(NuGetConfigPath)/packages.config"
                -ConfigFile "$(NuGetConfigPath)/nuget.config"
                -OutputDirectory "$(NuGetInstallDir)"
                -ExcludeVersion
                -Noninteractive

          - task: VSBuild@1
            displayName: 'Build X++ models'
            inputs:
              solution: '$(SolutionPath)'
              vsVersion: '17.0'
              msbuildArgs: >
                /p:BuildTasksDirectory="$(CompilerPackage)/DevAlm"
                /p:MetadataDirectory="$(MetadataPath)"
                /p:FrameworkDirectory="$(CompilerPackage)"
                /p:ReferenceFolder="$(PlatformBuildRef)/ref/net40;$(App1BuildRef)/ref/net40;$(App2BuildRef)/ref/net40;$(AppSuiteBuildRef)/ref/net40;$(MetadataPath);$(Build.BinariesDirectory)"
                /p:ReferencePath="$(CompilerPackage)"
                /p:OutputDirectory="$(Build.BinariesDirectory)"
                /p:CompilerMetadata="$(Build.BinariesDirectory)"

          # The packaging task needs NuGet 3.3.0 or earlier
          - task: NuGetToolInstaller@1
            displayName: 'Install NuGet 3.3.0'
            inputs:
              versionSpec: '3.3.0'

          - task: XppCreatePackage@3
            displayName: 'Create unified package'
            inputs:
              XppToolsPath: '$(CompilerPackage)'
              CreateCloudPackage: true
              CloudPackagePlatVersion: '$(PlatformVersion)'
              CloudPackageAppVersion: '$(ApplicationVersion)'
              CloudPackageOutputLocation: '$(UnifiedPackageOutput)'
              DeployablePackagePath: '$(Build.ArtifactStagingDirectory)/AXDeployableRuntime.zip'

          # Deploying expects a .zip, not a folder
          - task: ArchiveFiles@2
            displayName: 'Zip unified package'
            inputs:
              rootFolderOrFile: '$(UnifiedPackageOutput)'
              includeRootFolder: false
              archiveType: 'zip'
              archiveFile: '$(Build.ArtifactStagingDirectory)/UnifiedPackage.zip'

          - publish: '$(Build.ArtifactStagingDirectory)/UnifiedPackage.zip'
            artifact: 'UnifiedPackage'
            displayName: 'Publish unified package'
```

</div>

What to set:

| Variable | Set it to |
|---|---|
| `PlatformVersion` | The 7.0.x version from `packages.config` |
| `ApplicationVersion` | The 10.0.x version from `packages.config` |
| `MetadataPath` | The folder that directly contains your package folders |
| `SolutionPath` | The build solution from Step 2 |
| `NuGetConfigPath` | The folder holding the two files from Step 7 |

What each step does:

| Step | What it does |
|---|---|
| Restore Microsoft build packages | Downloads the five packages from your feed. `-ExcludeVersion` keeps version numbers out of the folder names, so the paths in the variables never change. |
| Build X++ models | Compiles the solution with MSBuild. The `/p:` arguments point the build at the compiler, the reference packages, your code, and the output folder. |
| Install NuGet 3.3.0 | The packaging task needs NuGet 3.3.0 or earlier. |
| Create unified package | Packages the compiled output. `CreateCloudPackage: true` is what makes it a Power Platform unified package. |
| Zip unified package | Turns the package folder into a single `.zip`. |
| Publish unified package | Saves the zip as a pipeline artifact named `UnifiedPackage`. |

A few notes:

- **`vsVersion: '17.0'` means Visual Studio 2022,** which was on the `windows-latest` image at the time of writing.
- **It needs a Windows agent.** The X++ build doesn't run on Linux.
- **`trigger: none` means it only runs when you start it.** Triggers on `test` and `main` come later in the series.

## Step 9: Commit and create the pipeline

### Commit through the branch flow

1. On your feature branch, check that these are in place:
   - `azure-pipelines.yml` in the repo root
   - `Pipelines/nuget.config` and `Pipelines/packages.config`
   - `Projects/BuildProject/`, with the solution and its projects
   - any `.gitignore` re-include lines from Step 3, and the DLLs they cover
2. In Visual Studio's **Git Changes**, review the list. No build output should appear.
3. Commit, push, and merge into `test` with a pull request.

### Create the pipeline

1. In Azure DevOps, open **Pipelines > Pipelines** and select **New pipeline**.

![Azure DevOps Pipelines page with Pipelines selected in the menu and the New pipeline button highlighted](./images/build-unified-package/08-new-pipeline.png)

2. Select **Azure Repos Git**, then your repository.
3. Select **Existing Azure Pipelines YAML file**.
4. Set **Branch** to `test` and **Path** to `/azure-pipelines.yml`, then select **Continue**.
5. On **Review your pipeline YAML**, open the dropdown beside **Save and run** and select **Save**. Don't run it yet.

![The New pipeline wizard on the Review step, with the Connect, Select, Configure, and Review stages and the Save and run button with its dropdown](./images/build-unified-package/09-review-save.png)

> **The branch you run decides what gets built.** A pipeline reads its YAML, and the code it builds, from the branch you pick. Until the files reach `main`, run it from `test`. Once you've promoted them, run from `main` to package production code.

## Step 10: Run it and check the package

1. Open the pipeline, select **Run pipeline**, choose the `test` branch, and select **Run**.
2. If the run pauses with a message that it needs permission to access a resource, select **View**, then **Permit**.
3. When the run finishes, open it and download the **UnifiedPackage** artifact from **Related**.

A first run on a new pipeline often fails. The troubleshooting table below covers the causes we hit.

### Check the package before you deploy it

A package with no compiled code deploys "successfully" and changes nothing. The first empty package we deployed ran for 74 minutes, reported success, and left the environment exactly as it was. This check takes a minute. Open the zip and go to **PackageAssets**:

- **There's one `_managed.zip` per package** you built. The count should match the number of projects in your build solution.
- **Each one is a plausible size.** A package with reports or resources is several MB.
- **Each one contains DLLs.** Open one to check. A module under 1 MB with no DLLs inside holds no code.

Here's what a good package looked like in our run, with the package names made generic:

```text
UnifiedPackage.zip
├── TemplatePackage.dll
└── PackageAssets/
    ├── packagea_1_0_0_1_managed.zip   111 MB    18 DLLs
    ├── packageb_1_0_0_1_managed.zip   1.3 MB     2 DLLs
    ├── packagec_1_0_0_1_managed.zip   1.2 MB     2 DLLs
    ├── packaged_1_0_0_1_managed.zip   10.3 MB    2 DLLs
    └── packagee_1_0_0_1_managed.zip   1.1 MB     4 DLLs
```

Five projects in the build solution, five modules, and every one of them has compiled code in it.

> **About the `_1_0_0_1` in the file names:** that's the version of the Dataverse wrapper around each package, not your model version. Every package we produced had the same value.

## Troubleshooting

Most failures on a new pipeline come from a mismatched version, a missing file, or a missing permission. Read the first error in the log, not the last; later errors are usually consequences of the first.

| Where | Symptom | Cause and fix |
|---|---|---|
| Pushing packages | `402 (Payment Required ... max quantity has been exceeded)` | Free Artifacts storage is full. Set up billing, or delete packages and empty the feed's Recycle Bin (Step 6). |
| Restore step | `401` or "unauthorized" | The pipeline signs in to the feed as the project's build service, not as you. In the feed's **Settings > Permissions**, give **&lt;Project&gt; Build Service (&lt;org&gt;)** at least the **Reader** role. |
| Restore step | A package version can't be found | `packages.config` names a version that isn't in the feed. Make them match what you pushed. |
| Build step | Missing reference or assembly errors | A DLL the code needs isn't in Git (Step 3), or the build order is wrong (Step 2). |
| Packaging step | A version-related failure | `PlatformVersion` or `ApplicationVersion` doesn't match the restored packages. Keep all three places in step (Step 7). |
| Visual Studio | `DownloadAssets - Early Exit as ... is not a Unified Dev environment` | Visual Studio is connected to a sandbox, which provides no build tools. Connect to a UDE. |
| Visual Studio | **Configure Metadata** is missing from the Dynamics 365 menu | A known quirk. Open **Infolog** from the same menu, then look again. |
| After deploying | It "succeeded" but nothing changed | The package had no compiled code. Check every package before deploying (Step 10), and don't use Create Deployment Package. |

> **Use short paths,** such as `C:\temp`, for downloads and working folders. X++ metadata has deep folder names, and Windows path limits are easy to hit.

## What's next

You now have a pipeline that builds your code into a unified package, and a quick way to prove the package actually contains it. That's the foundation for gated check-ins and automated deployments. In Part 3, I'll deploy the package: setting up sign-in with a service connection, adding a deploy stage, working around the hosted agent's time limit, and deploying by hand with the Power Platform CLI.

Thanks for reading,\
James

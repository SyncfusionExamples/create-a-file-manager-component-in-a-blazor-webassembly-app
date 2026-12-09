# Create a File Manager Component in a Blazor WebAssembly App

## Project Overview
This sample demonstrates how to create and configure the Syncfusion [Blazor File Manager](https://www.syncfusion.com/blazor-components/blazor-file-manager) component in a Blazor Web App that uses the interactive WebAssembly render mode. The File Manager sends its requests to a server-side controller that uses `PhysicalFileProvider` to browse, upload, download and preview the files stored in the `Data/Files` folder of the server project.

## Features
- Uses the Syncfusion Blazor `SfFileManager` component to browse files and folders.
- Configures the `FileManagerAjaxSettings` with the `Url`, `DownloadUrl`, `UploadUrl` and `GetImageUrl` endpoints.
- Handles the file operations in the `FileManagerController` through the `PhysicalFileProvider` class.
- Reads the files from the `Data/Files` folder in the server project.
- Uploads files and downloads files or folders.
- Previews images directly in the File Manager.
- Renders the page with `InteractiveWebAssemblyRenderMode` (prerender disabled).

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- .NET 10 SDK
- A Syncfusion license key. Register it at startup with `SyncfusionLicenseProvider.RegisterLicense` to remove the trial banner. Refer to the [Syncfusion license key documentation](https://help.syncfusion.com/common/essential-studio/licensing/overview).

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/create-a-file-manager-component-in-a-blazor-webassembly-app.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the solution file:

   `CreateFileManagerSample.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `CreateFileManagerSample`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the File Manager displays the files and folders from the `Data/Files` folder.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the server project directory:

```bash
cd create-a-file-manager-component-in-a-blazor-webassembly-app/CreateFileManagerSample
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the File Manager displays the files and folders from the `Data/Files` folder.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor File Manager getting started documentation](https://blazor.syncfusion.com/documentation/file-manager/getting-started-with-web-app)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.

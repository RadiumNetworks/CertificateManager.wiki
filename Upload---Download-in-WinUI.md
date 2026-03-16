```c#
private async void UploadButton_Click(object sender, RoutedEventArgs e)
{
    var picker = new FileOpenPicker();
    picker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
    picker.FileTypeFilter.Add(".ps1");
    picker.FileTypeFilter.Add(".psm1");
    picker.FileTypeFilter.Add(".psd1");

    var hwnd = WinRT.Interop.WindowNative.GetWindowHandle(App.MainWindow);
    WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd);

    var file = await picker.PickSingleFileAsync();
    if (file != null)
    {
        _uploadedFileName = file.Name;
        ScriptInput.Text = await FileIO.ReadTextAsync(file);
        ShowStatus("File loaded: " + file.Name, InfoBarSeverity.Informational);
    }
}
```


```c#
private async void DownloadButton_Click(object sender, RoutedEventArgs e)
{
    if (string.IsNullOrEmpty(_signedScriptContent))
        return;

    var picker = new FileSavePicker();
    picker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
    picker.FileTypeChoices.Add("PowerShell Script", new[] { ".ps1" });
    picker.SuggestedFileName = _uploadedFileName ?? "signed_script.ps1";

    var hwnd = WinRT.Interop.WindowNative.GetWindowHandle(App.MainWindow);
    WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd);

    var file = await picker.PickSaveFileAsync();
    if (file != null)
    {
        await FileIO.WriteTextAsync(file, _signedScriptContent);
        ShowStatus("Signed script saved: " + file.Name, InfoBarSeverity.Success);
    }
}
```
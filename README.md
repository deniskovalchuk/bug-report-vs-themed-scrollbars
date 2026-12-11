# Visual Studio Report

https://developercommunity.visualstudio.com/t/VS2026Regression-Scrollbars-remain-t/11194875

<h2>Problem description</h2>

Setting [`ImageThemingUtilities.ThemeScrollBars`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.platformui.imagethemingutilities.themescrollbars)
to `False` on a [`DialogWindow`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.platformui.dialogwindow) has no effect in Visual Studio 2026.
The scrollbars remain themed despite explicitly disabling scrollbar theming.

<h2>Prerequisites</h2>

Visual Studio 2026 with the **Visual Studio extension development** workload installed.

<h2>Steps to reproduce</h2>

1. Clone or download this repository.
2. Open the solution in Visual Studio 2026.
3. `Debug -> Start Debugging (F5)`.
4. In the opened experimental instance: `Tools -> Show Window`.

    **Expected behavior**  

    <img src="Images/unthemed-scrollbar-expected.png" alt="Image" />

    **Actual behavior**  

    <img src="Images/unthemed-scrollbar-actual.png" alt="Image" />

<h2>Additional Information</h2>

- This functionality works as expected in Visual Studio 2022.
- This problem can be observed in Visual Studio 2026 windows. For example, in `Extensions -> Customize Menu... -> Toolbars`.

  <img src="Images/customize-window.png" alt="Image" />

<h2>Environment</h2>

Microsoft Visual Studio Professional 2026 Version 18.13.0  
Microsoft Windows 11 Pro Version 10.0.26200 Build 26200

Welcome to the JUCE wiki!

Use the Menu to Navigate.

# Basic Juce Setup for Windows

1. Install Visual Studio Community: https://visualstudio.microsoft.com/vs/community/
2. Install GIT: https://git-scm.com/download/win
3. Install CMAKE: https://cmake.org/download/ (choose Windows x64 Installer)
4. Open the command prompt
5. [Windows key + R] to open the run dialog, then type “cmd.exe” and click OK. You can also go to your C:\ folder and use [Alt + F], and click "Open Windows Powershell" to open up the powershell prompt in the C:\ folder. 
6. Navigate to root directory with the command:
```BASH
cd C:\
```
7. Clone the JUCE repository:
```BASH
git clone https://github.com/juce-framework/JUCE.git
```
8. Navigate to the JUCE directory:
```BASH
cd C:\JUCE\
```
9. Build the Projucer app:
```cmake
cmake . -B cmake-build -DJUCE_BUILD_EXAMPLES=ON -DJUCE_BUILD_EXTRAS=ON
cmake --build cmake-build --target Projucer
```
10. Open Windows Explorer and navigate to the directory:
```
C:\JUCE\cmake-build\extras\Projucer\Projucer_artefacts\Debug\
```
11. Right-click “Projucer.exe” select “Send to” -> “Desktop (create shortcut)”

You can now select the Projucer app from your desktop, load an example project, open it in Visual
Studio, and select debug to run on your machine.


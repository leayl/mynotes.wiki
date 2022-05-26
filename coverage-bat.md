```
: Install coverage tool first with following command
: (venv) C:\> pip install --proxy= --trusted-host st01nbx01 -i https://a.newegg.org/artifactory/api/pypi/newegg-pypi/simple coverage
@echo off
echo Running tests ...
coverage run --source api -m unittest discover --start-directory test --pattern test_*.py

echo Generating coverage report ...
set CONVERAGE_PATH=%CD%\htmlcov
rmdir /q /s %CONVERAGE_PATH%
coverage html --directory=%CONVERAGE_PATH%
SET COVERAGE_REPORT=%CONVERAGE_PATH%\index.html

echo Detecting Installed Browser ...

SET CHROME_PATH="%ProgramFiles(x86)%\Google\Chrome\Application\chrome.exe"
if not exist %CHROME_PATH% (
    SET CHROME_PATH="%ProgramFiles%\Google\Chrome\Application\chrome.exe"
)

SET IEXPLORE="%ProgramFiles(x86)%\Internet Explorer\iexplore.exe"
if not exist %IEXPLORE% (
    SET IEXPLORE="%ProgramFiles%\Internet Explorer\iexplore.exe"
)

SET BROWSER=%CHROME_PATH%
if exist %BROWSER% (
    echo Chrome Detected!
) else (
    SET BROWSER=%IEXPLORE%
    echo Chrome was not installed, using Microsoft IE to load coverage report.
)

echo Loading Coverage report %COVERAGE_REPORT% ...
%BROWSER% %COVERAGE_REPORT%
```
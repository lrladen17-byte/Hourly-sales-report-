1. Create a PRIVATE GitHub repository.
2. Add file > Upload files: upload every file from this zip except README.txt and build.yml.
3. Add file > Create new file, name it .github/workflows/build.yml, paste the contents of build.yml, Commit.
4. Open the Actions tab, wait for the green tick, open the run, download RangpurReport-APK.
5. Extract it and install the APK (allow "Install unknown apps"). Needs Android 10 or newer.
Keep app-key.p12: it lets new versions install over the old one without losing saved reports.

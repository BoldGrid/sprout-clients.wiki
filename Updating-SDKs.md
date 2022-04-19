# Updating the WordPress Freemius SDK
1. Navigate to the GitHub repo: [WordPress Freemius SDK](https://github.com/Freemius/wordpress-sdk)
2. Download the latest released version.
3. Navigate to your Development environment where the sprout-clients repo is cloned.
4. Check out a new branch from master: `git checkout -b freemius-update-{version}`
Example: `git checkout -b freemius-update-2.4.3.zip`
5. Navigate to the following path `sprout-clients/controllers/updates/`.
6. Upload the zip to your Development environment.

_If you are using cPanel to manage your server you can upload the folder via Filemanager. If you do not have a GUI for your file management you will need to upload the zip via the command line_

I recommend using the following command: `wget https://github.com/Freemius/wordpress-sdk/archive/refs/tags/{version}`

Example: `wget https://github.com/Freemius/wordpress-sdk/archive/refs/tags/2.4.3.zip`

You can get the URL to the most recent stable version by right-clicking on the zip in GitHub.

7. Unzip the file.
8. The folder name will be wordpress-sdk-{version}. Delete the current folder called freemius-sdk. Rename wordpress-sdk-{version} to freemius-sdk.
9. Commit the changes and push the branch to GitHub.
10. Create the pull request and have the update reviewed.
11. Once approved merge to Master.

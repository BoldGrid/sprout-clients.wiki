# Merging branches
All work committed should be on a new branch, submitted in a pull request to be merged into the master branch. If there is a bug fix to be released ahead of the pending items in the master branch, then tag the patch branch, use it for the deployment, and then merge it into the master branch.

For help with Git and GitHub, please go to Working-with-Git-and-GitHub.

# Update version and changelog
* readme.txt
* sprout-clients.php

# Testing Release
Once all branches have been merged. Via the commandline zip up the plugin files. From the plugin directory (~/path/to/plugin/sprout-clients/) run `zip -r sprout-clients-{version}.zip ./ -x *.git*`.

Example: `zip -r sprout-clients-3.2.zip ./ -x *.git*`

1. Create a new release. You will want to label this {version}-rc1, {version}-rc2, etc.
2. Add to the description anything that has been changed or updated (You can copy the information from the changelog in readme.txt). 
3. **Make sure you check the box making this a pre-release.** 
4. Upload the zip created above. 
5. Save the release and provide it to QA for testing.

# Create Release and Publish in the WordPress.org directory
Once all testing has been complete you will create a new release with the version number and upload the final zip. 
1. Create a new release. You will want to label this {version}
2. Add to the description anything that has been changed or updated (You can copy the information from the changelog in readme.txt). 
3. Upload the zip created above. 
4. Save the release.

In order to publish to the WordPress SVN repository, you must have valid credentials to authenticate and write to the repository.

The committers are listed in the Plugin Advanced page.

If you do not have a local copy of the SVN repo, then checkout the remote copy using the following commands:
```
mkdir -p ~/svn/wp-plugins/sprout-clients
cd ~/svn/wp-plugins/
svn checkout https://plugins.svn.wordpress.org/sprout-clients
```

If you want to configure Git credential storage to save your username and password:
```
git config --global credential.helper store
```

In SSH, create, clone, and change to your Git repo directory and run the plugin-deploy.sh bash script with an optional SVN comment.
```
mkdir -m 0700 ~/repos
cd ~/repos/
git clone https://github.com/BoldGrid/sprout-clients.git
./plugin-deploy.sh "Patch release"
```


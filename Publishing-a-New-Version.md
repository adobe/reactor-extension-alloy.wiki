Only Adobe employees are eligible to publish new extension versions.

## One week prior

### Update Alloy reference
Often, the AEP Web SDK and AEP Web SDK Launch extension will be released in tandem. If changes in the extension require an updated Web SDK version, follow these steps:

1. Initialize a new release in Alloy. You may have already done these first 3 steps as part of the Alloy release process.
1. Drag the Alloy release card to either the "Alpha" or "Beta" column.
1. Wait for the release to complete. The library must be pushed to NPM before the next step.
1. In the launch extension repo, run the following command replacing "2.6.0-beta.0" with the version released in the previous step: `npm install @adobe/alloy@2.6.0-beta.0`
1. Commit the change, open a PR, get reviews, and merge into main.

The automated release process will update this reference whenever a new release occurs. It will updated it to the greatest release number that has the same major, minor, and patch number.

### Build a prerelease version
1. Navigate to the [Initialize Intended Release Workflow](https://github.com/adobe/reactor-extension-alloy/actions/workflows/initializeRelease.yml) on GitHub. Click "Run workflow".  Choose "main" as the branch, and type in the appropriate release type (major, minor, or patch).
1. Wait for the workflow to complete.
1. Navigate to the [Release Project](https://github.com/adobe/reactor-extension-alloy/projects/1). Drag the card that was just created from the "New" column to the "Beta" column.

Once the deploy workflow is complete, you should see the new extension version in Launch under the Unified JS org. Note in order to use this development extension in a property, you must have the advanced option, "Configure for extension development" checked. 

### Pre-release steps
1. Fork https://git.corp.adobe.com/AdobeDocs/experience-platform.en
1. Add release notes to `help/edge/extension/web-sdk-ext-release-notes.md`. You can look through merged pull requests and commits, or look at the auto generated notes on the issue that was created to track the release.
1. Create a pull request against the main fork.
1. Notify Ben Robison of the intended release date so his team can schedule time for the manual review.

## Week leading up to release

Any new commits or merges to main will trigger a new release build, and a new version pushed to Launch. Complete any testing and bugs fixes during this time.

### Manually trigger new release build
If you made a change to Alloy without a change to the extension, you will need to manually trigger a new release build. Merges and commits to the extension will do this automatically.

1. Navigate to the [Trigger Release Workflow](https://github.com/adobe/reactor-extension-alloy/actions/workflows/triggerRelease.yml).
1. Click the Run workflow button, and ensure the "main" branch is selected.

## Day of release

1. If the new extension version depends on a new Alloy version, ensure Alloy has been released.
1. Drag the release card to the "Release" column.
1. Wait for the build to complete.
1. Fill out the [Launch Internal Extension Release form](https://adobe.allegiancetech.com/cgi-bin/qwebcorporate.dll?idx=8BTT4F) requesting that the extension be released to public availability. The extension package ID can be found in the deploy logs.
1. Tell Ben Robison that the extension is ready to be reviewed.
1. This is the time to do any last minute testing of the final extension build.
1. Ensure the release notes pull request has been merged. Launch customers upgrade quickly and like to know what is in the version.
1. Tell Ben Robison that the extension is ready to be made publicly available.









## Manual Steps
1. Ensure you have extension upload rights for the Launch product within the Unified JS Lab Experience Cloud organization. If you need to be given rights or want to make sure you have rights before proceeding, please send a message to the internal `alloy-private-engs` Slack channel and someone with admin rights can help you.
1. Go to the [Adobe I/O Console](https://console.adobe.io/) and create an integration. Please see [these instructions in the Adobe Launch developer documentation](https://developer.adobelaunch.com/api/guides/access_tokens/#create-a-new-integration) on how to create an Adobe I/O integration for uploading Launch extensions. After completing the instructions, you should have a private key somewhere on your hard drive which you will use later to upload and release the extension.

## Release a development prerelease version
1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Make sure package.json references the latest version of alloy. Update to the latest version with `npm update @adobe/alloy` or install an alpha or beta version with `npm install @adobe/alloy@2.4.0-alpha.1` (replacing 2.4.0-alpha.1 with the desired version)
1. Run `npm ci` to ensure you have the latest dependencies.
1. Manually bump the version in `extension.json` with a prerelease version. Follow the same semantic versioning rules that you did for Alloy. The version used in the extension does not need to match the version used in Alloy. In fact, they'll often be different because we may make changes in the Alloy Launch extension that don't require changes in Alloy. Note that if the Alloy standalone library has incremented its minor version, the Alloy extension version should also increment its minor version (if not major version). This is because the Alloy extension has gained functionality by virtue of including the updated standalone library that has gained functionality.
1. Add and commit changed files (extension.json, package-lock.json, and package.json).
1. Version and tag the Alloy extension by running `npm version v0.0.1-beta.0`, where `0.0.1-beta.0` is whatever version you specified in `extension.json`.
1. Publish the git commits and the new tag to Github by running `git push origin main --follow-tags --no-verify`. Go to Github and ensure you see the newly added commits and tag.
1. At this point, it's good to test out the latest code before committing your local changes. Start by running `npm run package` to create a zip file you'll upload to Launch.
1. Run the following command to upload the zip file to Launch, except replace the arguments to match the Adobe I/O integration you previously created: `npx @adobe/reactor-uploader --private-key=/Users/jane/launchkeys/reactor_integration_private.key --org-id=97D1F3F459CE0AD80A495CBE@AdobeOrg --tech-account-id=14A533A72B181CF90A44410D@techacct.adobe.com --api-key=192ce541b1144160941a83vb74e0e74d --client-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. See the [reactor-uploader documentation](https://www.npmjs.com/package/@adobe/reactor-uploader) for more information. You may want to create a bash script that you can easily re-run in the future, but don't commit it to the git repository because the argument values will be specific to your Adobe I/O integration and may contain sensitive information. You can add your script's filename to a [global .gitignore](https://sebastiandedeyne.com/setting-up-a-global-gitignore-file/) on your machine if you'd like.
1. Once the zip file has been uploaded and processed, the new version will be available only to Launch properties configured for extension development within the Unified JS Lab organization. A property is configured for extension development if, during property creation, the creator checked the "Configure for extension development" checkbox found under "advanced options". Within a property configured for extension development within the Unified JS Lab within Launch, install (or upgrade to) the latest extension version, create some rules, create a library containing all the resources, and build the library. Then, place the Launch dev environment's embed code on a test page and test that your rules run properly. These steps are documented in more detail in the [Adobe Launch developer documentation](https://developer.adobelaunch.com/extensions/submissions/upload-and-test/#4-create-a-development-property). You can continue uploading code changes for the extension without having to increment the extension version as long as the extension is in development availability (we'll promote it to private availability later).
1. If there are bug fixes, add them as PRs and merge. Then follow the previous instructions to release another prerelease version (i.e. 0.0.1-beta.1).

## Release a development version
1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Make sure package.json references the latest version of alloy. Update to the latest version with `npm install @adobe/alloy@2.5.0` (where 2.5.0 is the latest version of alloy.) This should be a regular release version (i.e. no alpha or beta releases).
1. Run `npm ci` to ensure you have the latest dependencies.
1. Manually bump the version in `extension.json` with a prerelease version.
1. Version and tag the Alloy extension by running `npm version v0.0.1`, where `0.0.1` is whatever version you specified in `extension.json`.
1. Publish the git commits and the new tag to Github by running `git push origin main --follow-tags --no-verify`. Go to Github and ensure you see the newly added commits and tag.
1. Run the following command to upload the zip file to Launch, except replace the arguments to match the Adobe I/O integration you previously created: `npx @adobe/reactor-uploader --private-key=/Users/jane/launchkeys/reactor_integration_private.key --org-id=97D1F3F459CE0AD80A495CBE@AdobeOrg --tech-account-id=14A533A72B181CF90A44410D@techacct.adobe.com --api-key=192ce541b1144160941a83vb74e0e74d --client-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. See the [reactor-uploader documentation](https://www.npmjs.com/package/@adobe/reactor-uploader) for more information. You may want to create a bash script that you can easily re-run in the future, but don't commit it to the git repository because the argument values will be specific to your Adobe I/O integration and may contain sensitive information. You can add your script's filename to a [global .gitignore](https://sebastiandedeyne.com/setting-up-a-global-gitignore-file/) on your machine if you'd like.

## Release to public availability
1. Ensure release notes have been merged and published before continuing to the next step.
1. Fill out the [Launch Internal Extension Release form](https://adobe.allegiancetech.com/cgi-bin/qwebcorporate.dll?idx=8BTT4F) requesting that the extension be released to public availability.
1. Once the extension has been released to public availability, it's time to update JIRA. First, for each JIRA issue listed for the release in the [Release Planning wiki](https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=DMSArchitecture&title=Experience+Edge+Release+Planning), add a fix version of `alloy-0.0.1`, where `0.0.1` matches the version you just released. If the issue is a customer facing feature, it should be reported to Adobe Experience Platform management and in the Adobe Experience Platform release notes by adding a fix version of `AEP20.11`, where `20` is the current year and `11` is the month, and adding text to the Public Comment field reflecting what you want displayed as the release note.
1. After fix versions have been added, go to [Releases](https://jira.corp.adobe.com/projects/CORE?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=released-unreleased), click the pertinent Alloy release, and make sure all the relevant issues are included and have been completed. Navigate back to the [Releases](https://jira.corp.adobe.com/projects/CORE?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=released-unreleased), click the `...` next to the Alloy release, and click the "Release" menu option.


Congratulations! You've published a new version.
Only Adobe employees are eligible to publish new extension versions.

## One week prior

### Update Alloy reference
Often, the AEP Web SDK and AEP Web SDK Launch extension will be released in tandem. If changes in the extension require an updated Web SDK version, follow these steps:

1. Initialize a new release in Alloy. You may have already done these first 3 steps as part of the Alloy release process.
1. Drag the Alloy release card to either the "Alpha" or "Beta" column.
1. Wait for the release to complete. The library must be pushed to NPM before the next step.
1. In the launch extension repo, run the following command: `npm install @adobe/alloy@next`
1. Commit the change, open a PR, get reviews, and merge into main.

The automated release process will update this reference whenever a new release occurs. It will update it to the greatest release number that has the same major, minor, and patch number.

### Build a prerelease version
1. Navigate to the [Initialize Intended Release Workflow](https://github.com/adobe/reactor-extension-alloy/actions/workflows/initializeRelease.yml) on GitHub. Click "Run workflow".  Choose "main" as the branch, and type in the appropriate release type (major, minor, or patch).
1. Wait for the workflow to complete.
1. Navigate to the [Release Project](https://github.com/adobe/reactor-extension-alloy/projects/1). Drag the card that was just created from the "New" column to the "Beta" column.

Once the deploy workflow is complete, you should see the new extension version in Launch under the Unified JS org.

### Pre-release steps
1. Check the release notes on GitHub for the alpha and beta releases. Remove anything that shouldn't be user facing by adding the label "ignore-for-release" to the PRs. Update the title of any other PRs with something that is user facing (try to use past tense.) For any releases that should be updated, you can re-generate the release notes by: edit the release, delete the existing notes, click the auto-generate button, click save.
1. Ping Vlad Falon on the alloy-docs slack channel with a link to the release notes on GitHub, along with the intended release date. Ask him to create a release notes PR.
1. Test features and fix any bugs with pull requests. New commits on main will trigger a new alpha version automatically.
1. Notify the Launch team in [#launch-runtime](https://adobe-launch.slack.com/archives/C025KF4R1JT) of the intended release date so they can schedule time for the manual review. (They need about a week head's up)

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

### Final release steps
1. Fill out the [Launch Internal Extension Release form](https://www.feedbackprogram.adobe.com/c/r/DCExtensionReleaseRequest) requesting that the extension be released to public availability.
  * Your Name:
  * Experience Cloud Org ID: 97D1F3F459CE0AD80A495CBE@AdobeOrg
  * Extension Name: Adobe Experience Platform Web SDK
  * Extension Version Number: i.e. 2.14.1
  * extension_package ID: (Get this from the build output. It's an ID starting with "EP".)
  * I have released my extension as a Private extension: Yes (This is part of the automated release process.)
  * URL for Launch Property with the extension installed: i.e. https://experience.adobe.com/#/@unifiedjslab/sname:prod/data-collection/tags/companies/CO859be22ce3db4e648de0352469cd3df6/properties/PR6ffb88c467ab4e21b06849bff50aa9d0/overview
  * Please provide a few bullets about the functionality... Copy release notes.
  * Exchange listing URL: https://exchange.adobe.com/experiencecloud.details.106387.aep-web-sdk.html
  * Documentation: https://experienceleague.adobe.com/docs/experience-platform/edge/home.html
  * Release Notes: i.e. https://git.corp.adobe.com/AdobeDocs/experience-platform.en/pull/3433
  * Backward Compatibility: Yes
  * Git Repo: https://github.com/adobe/reactor-extension-alloy
  * Git Tag (published): i.e. v2.14.1
  * Git Tag (previous): i.e. v2.14.0
1. Tell the Launch team that the extension is ready to be reviewed.
1. This is the time to do any last minute testing of the final extension build.
1. Ensure the release notes pull request has been merged. Launch customers upgrade quickly and like to know what is in the version.
1. Tell the Launch team in [#launch-runtime](https://adobe-launch.slack.com/archives/C025KF4R1JT) that the extension is ready to be made publicly available.
1. Once the extension has been released to public availability, it's time to update JIRA. First, for each JIRA issue listed for the release in the [Release Planning wiki](https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=DMSArchitecture&title=Experience+Edge+Release+Planning), add a fix version of `alloy-0.0.1`, where `0.0.1` matches the version you just released. If the issue is a customer facing feature, it should be reported to Adobe Experience Platform management and in the Adobe Experience Platform release notes by adding a fix version of `AEP20.11`, where `20` is the current year and `11` is the month, and adding text to the Public Comment field reflecting what you want displayed as the release note.
1. After fix versions have been added, go to [Releases](https://jira.corp.adobe.com/projects/CORE?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=released-unreleased), click the pertinent Alloy release, and make sure all the relevant issues are included and have been completed. Navigate back to the [Releases](https://jira.corp.adobe.com/projects/CORE?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=released-unreleased), click the `...` next to the Alloy release, and click the "Release" menu option.

## Manual Steps
1. Ensure you have extension upload rights for the Launch product within the Unified JS Lab Experience Cloud organization. If you need to be given rights or want to make sure you have rights before proceeding, please send a message to the internal `alloy-private-engs` Slack channel and someone with admin rights can help you.
1. Go to the [Adobe I/O Console](https://console.adobe.io/) and create an integration. Please see [these instructions in the Adobe Launch developer documentation](https://developer.adobelaunch.com/api/guides/access_tokens/#create-a-new-integration) on how to create an Adobe I/O integration for uploading Launch extensions. After completing the instructions, you should have a private key somewhere on your hard drive which you will use later to upload and release the extension.
1. Make sure you're on the `main` branch and have pulled the latest changes.
1. Follow the steps above under "Update Alloy Reference".
1. Run `npm ci` to ensure you have the latest dependencies.
1. Run `npm version minor` replacing minor with major or patch as needed. This will update the extension.json version as well.
1. Run `git push origin main --follow-tags`
1. Run `npm run package`
1. Run the following command to upload the zip file to Launch, except replace the arguments to match the Adobe I/O integration you previously created: `npx @adobe/reactor-uploader --private-key=/Users/jane/launchkeys/reactor_integration_private.key --org-id=97D1F3F459CE0AD80A495CBE@AdobeOrg --tech-account-id=14A533A72B181CF90A44410D@techacct.adobe.com --api-key=192ce541b1144160941a83vb74e0e74d --client-secret=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. See the [reactor-uploader documentation](https://www.npmjs.com/package/@adobe/reactor-uploader) for more information. You may want to create a bash script that you can easily re-run in the future, but don't commit it to the git repository because the argument values will be specific to your Adobe I/O integration and may contain sensitive information. You can add your script's filename to a [global .gitignore](https://sebastiandedeyne.com/setting-up-a-global-gitignore-file/) on your machine if you'd like.
1. Once the zip file has been uploaded and processed, the new version will be available only to Launch properties configured for extension development within the Unified JS Lab organization. A property is configured for extension development if, during property creation, the creator checked the "Configure for extension development" checkbox found under "advanced options". Within a property configured for extension development within the Unified JS Lab within Launch, install (or upgrade to) the latest extension version, create some rules, create a library containing all the resources, and build the library. Then, place the Launch dev environment's embed code on a test page and test that your rules run properly. These steps are documented in more detail in the [Adobe Launch developer documentation](https://developer.adobelaunch.com/extensions/submissions/upload-and-test/#4-create-a-development-property). You can continue uploading code changes for the extension without having to increment the extension version as long as the extension is in development availability (we'll promote it to private availability later).
1. Go to [the releases page of this repo](https://github.com/adobe/reactor-extension-alloy/releases), click "Draft New Release". Choose the tag created for the release, and upload the package zip file as an asset. Save the new release.
1. If there are bug fixes, add them as PRs and merge. Then follow the previous instructions to release another prerelease version (i.e. 0.0.1-beta.1).
1. Promote the extension to private availability using @adobe/reactor-releaser using the same parameters as @adobe/reactor-uploader except do not include the name of the package.
1. Follow the steps under "Pre-release steps".
1. Follow the steps under "Final release steps".
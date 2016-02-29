## Executive summary
1. gulp prepare-release --bump minor  
instead of `minor`, `major|minor|patch|prerelease` are also valid options
2. push the changes to master
3. create release tag in Github (add most important changes, such as breaking changes/added features/fixed bugs to the description from the changelog)
4. run `npm publish` (note: NPM credentials are required)

* * *

## Detailed instructions

#### Introduction

Aurelia-Toolkits release process is slightly different from the process used by Aurelia core team. We **always** create the release from the `master branch` of **[aurelia-kendoui-bridge](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge)**. Since we maintain new development in branches named after repository milestones (**[here is the milestone 0.6.0](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge#boards?repos=44544444&milestone=0.6.0-)** showing that adriatic is developing [QR Code](http://demos.telerik.com/kendo-ui/qrcode/index) and [Splitter](http://demos.telerik.com/kendo-ui/splitter/index) components):

![image](https://cloud.githubusercontent.com/assets/2712405/13402020/71584274-dedc-11e5-9bf3-e02e024ed890.png)

it means that before releasing any new version, we need to merge the related branch into master. In the above example, we would have to merge branch **0.6.0** into the `master` before starting to create the release. See **[this](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Merging-development-branch-to-master)** document for more details on merging
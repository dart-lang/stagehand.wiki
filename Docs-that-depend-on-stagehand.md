This page lists docs that depend on stagehand templates.
If you modify a template, please make sure that *.dartlang.org docs get updated.
If you can, also notify authors of other pages that depend on the template.

## Pages that depend on individual templates

The following pages contain code/screenshots/descriptions that might need updates when the depended-on template changes. If you find another dependent page, please add it (separating pages with `<br>`).

| Template               | Dependent page |
| ---------------------- | -------------- |
| console-full           | https://dart.dev/tutorials/server/get-started<br>https://www.dartlang.org/tutorials/dart-vm/get-started |
| package-simple         | _None_         |
| server-shelf           | _None_         |
| web-angular            | https://dart.dev/web/debugging |
| web-simple             | https://dart.dev/tutorials/web/get-started |
| web-stagexl            | _None_ |

Notes about template name changes:
* In Stagehand 1.0.14, Console Application -> Simple Console Application.
* In Stagehand 1.0.21, web-angular-quickstart -> web-angular-simple, and Angular QuickStart Example -> Simple Angular Example.
* In Stagehand 1.1.2, we removed console-simple and web-angular-simple. We also tweaked many of the template names and descriptions.


## Pages that depend on the list of templates

These pages show the New Project screen, link to a template, or otherwise depend on one of the strings associated with each template. Make sure these pages are updated whenever you add or remove a template, or change a template's name or description.

* https://dart.dev/tutorials/server/cmdline
* https://github.com/google/stagehand/blob/master/README.md (publishing it updates
  https://pub.dartlang.org/packages/stagehand).
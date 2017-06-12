# Set the current copy of Stagehand to be the default

1. Deactivate your usual stagehand, if any, to avoid confusion:<br>
    `pub global deactivate stagehand`

1. Activate your clone of stagehand:<br>
    `pub global activate --source path ~/my_dir/stagehand`

# Create an app from the template

For example, for web-angular:

    mkdir ../my_new_app
    cd ../my_new_app
    stagehand web-angular

# Run the app

The console should show setup and execution instructions. Try them out.

# Reset stagehand

    pub global deactivate stagehand
    pub global activate stagehand

# Troubleshooting

If you didn't get the files you expected, make sure you did the following:

* Used `git branch` to go to the stagehand branch with your changes.
* Ran `dart tool/grind.dart build` if you changed any of the templates.
* Ran `pub global activate` correctly. If you're in the root of your stagehand clone, use this:<br>
    `pub global activate --source path .`

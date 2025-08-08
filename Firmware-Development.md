**note: all badge dev scripts assume Linux, WSL, or some other bash-similar shell.**

## To develop firmware for the badge locally:

1. Clone this repo.
2. cd into the Code repository.
3. To run your firmware on the badge, use `make run PORT=<port>`. `make upload PORT=<port>` and `make compile` are also available if you want to upload but not run and compile but not upload, respectively.

## To distribute a fork of the firmware:
The webflasher supports this via the "upload custom firmware" functionality. This is intended for if you've made a fork of the firmware that won't be merged into mainline but you would still like to distribute to some people.

1. Run `make compile` in the `Code/` directory.
2. Create a zip of the `Code/build` directory. Make sure the contained files are in the root of the zip file - something like `zip -r ~/Downloads/firmware.zip .` from the `Code/build` directory should work.
3. Test this zip file by wiping your badge in the webflasher then uploading your custom firmware.
4. Assuming this works, distribute your firmware.zip file to others and have them follow the same process of wiping the badge and installing custom firmware.

## To make a new version available in the webflasher:

1. Test your firmware. Do this by following the first 3 steps of the above "distribute a fork" section.
2. Increment `Code/VERSION`.
3. Make and merge a PR from the `main` branch of this repo to the `deploy` branch. On merge, a GitHub action should kick in to build the firmware zip and dump it onto the `firmware-zips` branch.
4. Ensure that the webflasher finds the new version. (try wiping your board and doing a check for updates)
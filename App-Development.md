Welcome! This guide will walk you through developing and distributing a basic app for the Shipwrecked badge.

## Setup
1. Install `mpremote`, a tool that will let you connect to your badge. This usually looks something like `pip install --user mpremote`.
2. Creating a folder to hold your app. I'll call mine `badge-hello-world`.
3. *optional* - initializer a git repositiory and push your app to GitHub. Mine is [here](https://github.com/rivques/badge-hello-world).

## Create the Manifest
Here we'll create the app manifest, a file that tells the badge important information about your app.
1. Create a file called `manifest.json`. There are 2 values that we absolutely need here: a display name and an app number.
2. Pick a display name. This should be short and descriptive - I'll use "riv's hello".
3. Pick an app number. This is used by the badge (and especially the radio system) to tell apps apart. [Generate a random number between 10 and 65535](https://duckduckgo.com/?q=random+number+between+10+and+65535&t=lm&ia=answer), and check [the Slack canvas](https://hackclub.slack.com/docs/T0266FRGM/F099BBQ9E0K) to make sure it's not already in use. I got 41924.
4. Put this information into the `manifest.json` file, like this:
        

        {
            "displayName": "<your display name>",
            "appNumber": <your app number>
        }

    Mine looks like this:

        {
            "displayName": "riv's hello",
            "appNumber": 41924
        }

5. Also put this information into [the Slack canvas](https://hackclub.slack.com/docs/T0266FRGM/F099BBQ9E0K), so others know about your app:
<img width="821" height="161" alt="image" src="https://github.com/user-attachments/assets/b47a4627-0c81-46df-aea8-28b4c88ff822" />

## Create `main.py`
Now we'll start writing actual code.

1. Create a file called `main.py`.
2. Start by pasting in this code:

        import badge

        class App(badge.BaseApp):
            def on_open(self):
                # this method is called once, when the app opens
                self.logger.info("this app just launched!")
            
            def loop(self):
                # this method is called repeatedly while the app is running
                pass
    This makes the app's code available in the way the badge expects.

## Upload your app
In the terminal, run `mpremote connect <port> cp -r main.py manifest.json :/apps/<your-app-folder> + exec "import main"`, replacing <port> with the serial port of the badge (like `COM7` or `/dev/ttyACM1`) and <your-app-name> with the name of the folder containing your app is.

This will:
* connect to the badge on the specified port
* copy `main.py` and `manifest.json` into a folder on the badge
* start the badge running

After doing this, you should see a bunch of log messages. Launch your app from the home screen and you should see even more, ultimately ending with something like "INFO:riv's hello:this app just launched!"

**Note: If you break your code into multiple files (e.g. you add a sprites.py to handle sprite drawing logic for your game), you'll need to add that file to the copy command. If you have a ton of files and you don't want to type each one out, you can use `...cp -r . :/apps/<your-app-folder>...`, but be aware that this will also copy other files in your directory like your README or your Git history, which will take up space on the badge without being useful. Whether or not you make that tradeoff is up to you.**

## Iterate!
Add features! Check out the [App API reference](https://github.com/mpkendall/shipwrecked-pcb/wiki/App-API-reference) to learn how to use the many capabilities of the badge, like drawing on the screen, using the radio, or adding a logo for your app on the home screen. Here's where my `main.py` ended up after a little work:

    import time
    import badge
    from badge.input import Buttons

    class App(badge.BaseApp):
        def on_open(self):
            # this method is called once, when the app opens
            self.logger.info("this app just launched!")

            self.counter = 0

            badge.display.fill(1)
            badge.display.nice_text("Hello, World!", 0, 0, 24
            badge.display.show()

        def loop(self):
            # this method is called repeatedly while the app is running
            if badge.input.get_button(Buttons.SW4):
                self.logger.info("SW4 pressed!")
                badge.display.fill(1)
                badge.display.nice_text(f"Counter: {self.counter}", 0, 10, 18)
                badge.display.show()
            self.counter += 1
            self.logger.info(f"Counter: {self.counter}")
            time.sleep(1)

## Distribute your app
Once you have an app you like, you can share it with others! You'll do this by providing a zip file that can be flashed with the [web flasher](https://badge.shipwrecked.hackclub.com).
1. Zip up your files. On Linux, this looks something like `zip -r ~/Downloads/<app-name-v1>.zip main.py manifest.json`. On other operating systems, make sure that whatever tool you use puts your code at the root of your zip file, not nested in a folder. Also, the note from the uploading section also applies here: instead of listing all your code files individually, you can just use `.`, but this will include space-using non-code files.
2. Test your zip by heading to the webflasher, deleting the existing version of the app on the badge, and using "Upload New App" with the zip you just made.
3. If it works, share the zip however you want! Others can follow the same process of using "Upload New App" in the webflasher to install your app.

## Support
If you want to look at my example app for help, you can find it [here](https://github.com/rivques/badge-hello-world). If you're looking for more examples, you can look at the [built-in apps](https://github.com/mpkendall/shipwrecked-pcb/tree/main/Code/apps), but be warned that they are not always how you should write things - much of their code was a) written before the badge codebase had solidified and b) written to do weird things (e.g., launch other apps) that most user apps shouldn't need to do.

If you want to talk to a human, check out the [#shipwrecked-badge-app-dev](https://slack.com/app_redirect?channel=C0993FSPD9D) channel! I (rivques) will try to be active there for the duration of Shipwrecked and will hopefully be able to help you out.
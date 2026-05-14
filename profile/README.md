# Army Special Operations Command
Welcome to the [NBTF] Army Special Operations Command repository! This organization exists to maintain places/applications used by ASOC, such as ASOC Virtual Clerk and others.

## Links
- Main Group: https://www.roblox.com/groups/14291077/NBTF-Army-Special-Operations-Command#!/about
- Discord Server: https://discord.gg/F29e7FbPwP

# Disclaimer
This organization is **not** affiliated with the United States Department of Defense/War or any of its child organizations/departments/units/etc.
This is, first and foremost, a ROBLOX group which operates within a ROBLOX game known as "Nuclear Blast Testing Facility".

# Contributing
Do you want to contribute to one of our projects? If so, here's how you can for our various different projects:

## ASOC Virtual Clerk
In order to contribute to ASOC Virtual Clerk, first:
- Clone the repository.
- Then, create a .env file, and be sure to include the following environment variables:
    - `BOT_TOKEN` - Set this as your bot's token (required for all uses)
    - `HOME_PROXY` - If you have a Home proxy, set this as the URL to your proxy (required for music-related features)
    - `MONGODB_URI` - Create a MongoDB instance (either local/cloud) and link to it. (required for all uses)
    - `ROBLOSECURITY` - Copy your ROBLOX account's ROBLOSECURITY cookie into this. It is recommended to use a spare testing account. (required for all uses)
    - `THIS_ENVIRONMENT` - Set to `TESTING`. Do not set to `PRODUCTION`, as this is only intended for the main production server.
    - `ROWIFI_API_KEY` - Create a new RoWifi API Key and set it to this. Also, you'll need to set the server ID to that of your own testing server manually (for now).

  Keep in mind, you will not be able to access:
  - Group ranking features (restricted)
  - The main database (you will have an isolated database for testing)

  You'll also need to modify:
  - config.json
      - You need to change the roles under TESTING to your server's roles instead. Also, yes, you'll need a spare testing server for this.
      - 
- Create the cookies directory, and add a file called yt-cookies.txt. (If you do not intend on testing music features, you may skip this.)
  - In the yt-cookies.txt file, be sure to copy over your YouTube cookies from your browser to the file.
    To export your cookies, you can use tools like cookies.txt or other resources.

- Run `npm install` in the project root directory. This will automatically install everything needed to run the project for you.
  - If you do not have Node.js/npm installed, install those before proceeding.

Now, you're ready to start contributing! Once you have tested your changes work (and there are no failures which are not a result of restrictions stated above)

# Contact
For questions regarding repository information, contributing, etc., please do not hesitate to contact @oscarstol on Discord. Further details will be explained as well as potential areas to contribute in.

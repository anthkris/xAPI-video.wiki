Inside of Moodle, in the Storyline 2 course, I used the xAPI Launch plugin: [https://moodle.org/plugins/mod_tincanlaunch](https://moodle.org/plugins/mod_tincanlaunch)

Grabbing the actor in this instance is doable by grabbing the information from the parameters sent to the launch link URL (there is some parsing necessary which is displayed in the code snippet). For those with privacy concerns, the plugin also allows you to NOT use email addresses as the identifier, relying instead on the Moodle ID number.

Outside of an LMS (or other environment where a user has to log in), trying to keep track of the actor is a much more slippery issue. 

Some possible options include:
* Generating an id randomly that sticks with a user, at least for the session
* Having the user enter an id or name (which could be falsified or end up inconsistent)
* Generate a random id without worrying about tracking individual users

See the comments of the [deep dive into the actor part of the xAPI statement](https://tincanapi.com/deep-dive-actor-agent/) for more information.
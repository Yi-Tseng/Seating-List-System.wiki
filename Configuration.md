To setup new server, edit config/config.js file (copy from config.js.sample first!)

Details:

* server_conf
 * port - server port, default is 80
* irc_conf - for IRC robot
 * server - IRC server
 * channel - IRC channel
 * bot_nick - Nickname for IRC robot
 * bot_pwd - Password for IRC robot, leave empty if there is no password
 * ws_port - deprecated field
* conference
 * name - Conference name
 * conference subtitle - subtitle
* redis_conf - Used for socket.io adaptor
 * host - redis server host
 * port - redis server port
* mongodb_conf
 * uri - MongoDB uri
* admin_pwd - hashed password for administrator, use 128 times md5 hash.
* cookieSecret - for cookie parser, deprecated
* gaid - ID for google analytics, leave empty if you don't want to use.


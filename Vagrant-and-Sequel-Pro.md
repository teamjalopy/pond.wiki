If you're using Sequel Pro (OS X) on your Host machine, you'll want to use the following settings to connect to your Vagrant box's MySQL server. You'll find the password for `root` in the top of the `provision.sh` script, it's being excluded here for obvious reasons of security.

* *Mode:* SSH
* *MySQL Host:* `127.0.0.1`
* *Username:* `root`
* *Password:* _see provision file_
* *SSH Host:* `127.0.0.1`
* *SSH User:* `vagrant`
* *SSH Password:* `vagrant`
* *SSH Port:* `2222`
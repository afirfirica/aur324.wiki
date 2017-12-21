1. Please install icecast server as described in "[How to install icecast server on Debian OS](https://freevps.us/thread-11358.html)".

2. Setup configuration
/etc/icecast2/icecast.xml
<on-connect>/home/icecast/bin/source-start</on-connect>

3. Setup callback shell script
Copy bin directory to /home/icecast/bin
"source-start" shell script will be launched when streaming is started.
You can insert the backend api calls in this script. ex: Call PHP page

4. Check streaming
http://xxx.xxx.xxx.xxx:8000/{mount_name}
Right now, android app is configured "test" as mount_name

PS: You need to change the android code to setup IP address of icecast server
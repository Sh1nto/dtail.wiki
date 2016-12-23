Welcome to the dtail wiki!

Create a putty session that will directly log you to the server with a user that is able read the required log.

In Putty setting go to "Connection" => "SSH" and type the following in the "Remote Command field"

`/path/to/dtail /var/log/apache2/error.log -p/mnt/sata/home/tim/public_html`

Now when you start the session, you will get direct the output of your error.log nicely formatted with auto blank lines.
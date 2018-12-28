How to run this website locally:

Simple:
1. Clone the repo

git clone https://github.com/mulark/mulark.github.io/

2. Install lighttpd

pacman -S lighttpd

3. Configure a lighttpd.conf

Change the port, document-root, and errorlog locations.
Set the mimetype for .svg files
> ".svg" => "image/svg+xml",

4. Run lighttpd with config file

lighttpd -f lighttpd.conf

5. Navigate to localhost:port in the web browser of your choosing.
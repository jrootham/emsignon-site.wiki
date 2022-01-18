The unix component systemd controls startup and shutdown of long running tasks known as services (amongst other things).  We need to use this to run server programs that listen to tcp/ip.  

* [General description](https://www.freedesktop.org/software/systemd/man/daemon.html)
* [Tutorial](https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6)
* [Unit configuration](https://www.man7.org/linux/man-pages/man5/systemd.unit.5.html)
* [Service configuration](https://www.man7.org/linux/man-pages/man5/systemd.service.5.html)

We implement this by writing .service files and symlinking them in /etc/systemd/system

In the Clojure programs we are relying on [jetty](https://purelyfunctional.tv/mini-guide/clojure-web-servers/) to properly handle the various signals, notably SIGTERM.
 
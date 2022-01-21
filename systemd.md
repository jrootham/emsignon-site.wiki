The unix component systemd controls startup and shutdown of long running tasks known as services (amongst other things).  We need to use this to run server programs that listen to tcp/ip.  

* [General description](https://www.freedesktop.org/software/systemd/man/daemon.html)
* [Tutorial](https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6)
* [Unit configuration](https://www.man7.org/linux/man-pages/man5/systemd.unit.5.html)
* [Service configuration](https://www.man7.org/linux/man-pages/man5/systemd.service.5.html)
* [Viewing logs](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)

We implement this by writing .service files and symlinking them in /etc/systemd/system

Logs are viewed with journalctl

In the Clojure programs we are relying on [jetty](https://www.eclipse.org/jetty/) to properly handle the various signals, notably SIGTERM.
 
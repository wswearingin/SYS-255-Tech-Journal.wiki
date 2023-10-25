### Base Configuration
1. Install httpd using yum
    > yum install -y httpd
2. Add HTTP and HTTPS to firewalld 
    > firewall-cmd --zone=public --permanent --add-service=HTTP
    > firewall-cmd --zone=public --permanent --add-service=HTTPS
    > firewall-cmd --reload
3. Disable welcome page
    > mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf.disabled
4. Enable & Start httpd
    > systemctl enable --now httpd

### Additional Config
Can install PHP using <be>
> yum install -y PHP

Index load order is set by the [DirectoryIndex](https://httpd.apache.org/docs/2.2/mod/mod_dir.html#directoryindex) directive.  By default HTML loads before PHP.
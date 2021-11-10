In this lab we had to set up a Apache web server along with PHP.

I used the following sites to help me begin set up..

[Apache Set-up](https://phoenixnap.com/kb/install-apache-on-centos-7)

PDF: https://drive.google.com/file/d/1NpK-iN4YXf_-qKuqc9wTJrf-z1q_UtR8/view?usp=sharing

[Apache set-up / alternative](https://www.rabanser.tech/2018/10/13/How-to-serve-websites-with-Apache-on-CentOS-7.html)

PDF: https://drive.google.com/file/d/1iruwWmqxsOQjXym8Pg1RaLjsDcVCELml/view?usp=sharing

[Installing PHP7](https://linuxize.com/post/install-php-7-on-centos-7/)

PDF: https://drive.google.com/file/d/16lYFoaaa_u9rRbkDx2pU-8RbWC67rS3g/view?usp=sharing

The only problem I had was, when attempting to view the web page, I forgot to unblock ports 80 and 443 so that they would be allowed through which was the main reason as to why the web page didn't want to show up. Secondly, all I had to do for the php code to output on the web page was to restart the web server ( (╯°□°）╯︵ ┻━┻ ) via **systemctl restart httpd**
Working through an fedora Xfce install on virtualbox.

  yum group install "C Development Tools and Libraries"

  yum install git-core git-gui


 sudo yum install pth-devel dvipng tcl-devel tk-devel bwidget libXaw-devel ncurses-devel readline-devel asciidoc source-highlight dblatex groff python-lxml autoconf  texlive blt-devel python-tools boost-devel tkinter boost-python-devel mesa-libGLU-devel  libudev-devel libusb-devel glibc-devel  gtk2-devel 


 ./configure --with-python=python2.7
 make

 sudo make setuid
 sudo touch /var/log/linuxcnc.log
 sudo cp rtapi/rsyslogd-linuxcnc.conf /etc/rsyslog.d/




